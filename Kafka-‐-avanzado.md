# Reintentos
En sistemas como este nos podemos encontrar que se puedan perder mensajes o bien no llegar al destino por cualquier razón, para ellos existen los sistemas de reintento para poder definir estrategias para que finalmente esos mensajes terminen llegando.

## (Producer) ACK - acknowledgement
Cuando produces (envías) un mensaje a Kafka, el producer espera una confirmación (acknowledgement) de los brokers. Ese ACK indica que el broker (o varios) ya recibieron y guardaron el mensaje en el log. Mediante esta propiedad es cuando se determina si se necesitan reintentos.

* Configuración principal: acks
   * `acks`=0 (fire and forget): El producer no espera ninguna confirmación así que nunca reintenta. Es ultra rápido (latencia mínima), pero si el broker falla o el mensaje se pierde, no te enteras.

⚠️ Nota: Se usa cuando la pérdida de algunos mensajes no importa (ejemplo: métricas, logs que no son críticos).

   * `acks`=1 (default): El broker líder de la partición confirma que ha recibido el mensaje y lo ha escrito en su log. Los replicas no confirman todavía, si el líder cae después de escribir pero antes de replicar, puedes perder mensajes. Aquí sí hay reintentos.

⚠️ Nota: Equilibrio entre rendimiento y fiabilidad.

   * `acks`=all o `acks`=-1: El líder espera a que todas las réplicas sincronizadas (ISR) confirmen antes de enviar el ACK al producer. Máxima durabilidad: el mensaje se considera confirmado solo si está replicado pero es más lento que acks=1, porque depende de varias confirmaciones. También hay reintentos.

⚠️ Nota:  Se usa cuando no quieres perder mensajes bajo ningún fallo.

## (Producer) Reintentos en el productor
El producer reintenta enviar un mensaje cuando no recibe el ACK esperado dentro del tiempo límite o hay un error transitorio.

```yml
# Ejemplo suave para una app con outbox pattern (explicado más adelante)
spring:
  kafka:
    bootstrap-servers: localhost:9092
    microservice-topic: identity-events
    producer:
      acks: all
      retries: 6
      delivery-timeout-ms: 60000
      retry.backoff.ms: 150
      request.timeout.ms: 5000
      enable.idempotence: true
```

```bash
Según el ejemplo este sería el ciclo:
Intento 1: 5s
Backoff 1: 0.15s
Intento 2: 5s
Backoff 2: 0.15s
Intento 3: 5s
Backoff 3: 0.15s
Intento 4: 5s
Backoff 4: 0.15s
Intento 5: 5s
Backoff 5: 0.15s
Intento 6: 5s

Total = 30.75s
Como el delivery.timeout eran 60s se llegan a cumplir todos los reintentos, si fuese de 20s llegaría a hacer solo 3.
```

### Parámetros clave en el Producer
Estos van en el application.yml o application.properties de la aplicación:
1. `retries`: Número máximo de reintentos antes de fallar. Ejemplo: retries=5 → intenta 5 veces más. En Kafka 2.x+, el valor por defecto es Integer.MAX_VALUE (reintentos ilimitados).

2. `delivery.timeout.ms`: Tiempo máximo total para entregar un mensaje (incluyendo todos los reintentos). Si se pasa este tiempo → el envío falla. Default: 120000 ms (2 min).

3. `retry.backoff.ms`: Tiempo de espera entre reintentos (delay antes de enviar al broker de nuevo). Default: 100 ms.

4. `request.timeout.ms`: Tiempo máximo que el producer espera un ACK del broker antes de considerar el envío como fallido. Default: 30 s.

5. `enable.idempotence` **(muy importante en reintentos)** : Si es true, el producer asegura que no habrá duplicados en los reintentos. Para activarlo la config debe ser: acks = all, retries > 0 y max.in.flight.requests.per.connection <= 5.

6. `max.in.flight.requests.per.connection`: Número máximo de requests enviadas por el producer a un broker antes de recibir ACKs, controla la concurrencia y evita reordenamiento de mensajes si hay reintentos. Valores típicos 1 → estricto orden de envío, cada mensaje espera ACK antes de enviar el siguiente, 5 (default en Kafka 2.x) → hasta 5 mensajes “en vuelo” al mismo tiempo.

También se puede configurar programáticamente en nuestro `KafkaConfig`:
```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

// Retries
props.put(ProducerConfig.RETRIES_CONFIG, 5);
props.put(ProducerConfig.RETRY_BACKOFF_MS_CONFIG, 200);

// Timeouts
props.put(ProducerConfig.REQUEST_TIMEOUT_MS_CONFIG, 15000);
props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 60000);

// Idempotencia para evitar duplicados en reintentos
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
props.put(ProducerConfig.ACKS_CONFIG, "all");
```

## (Consumers) Backoff exponencial, límites y DLT - Dead Letter Topic (`@RetryableTopic`)
Evita que un mensaje que falla “atasque” el consumidor y permite reintentos controlados sin bloquear el hilo del listener; si los reintentos fallan, el mensaje va a un DLT (dead letter topic / DLT) para inspección/retención. Spring Kafka ofrece @RetryableTopic para crear automáticamente topics de retry y DLQ. (Disponible desde Spring Kafka 2.7).

```java
// Listener que usa non-blocking retries y DLQ automáticos
// @RetryableTopic crea internamente topics de retry y un DLT con el sufijo que indiques
@RetryableTopic(
  attempts = "5",                                  // intentos totales antes de ir a DLT
  backoff = @Backoff(delay = 2000, multiplier = 2),// backoff exponencial (2s,4s,8s,...)
  dltTopicSuffix = ".DLT"                          // topic final donde van los mensajes fallidos
)
@KafkaListener(topics = "pedidos", groupId = "grupo-pedidos")
public void consumirPedidos(PedidoEvento evento) {
    // tu lógica de negocio; si lanza excepción, Spring reintenta según la config arriba
    procesarPedido(evento);
}
```
### ¿Qué hacemos con los mensajes en el DLT?
Hay varias estrategias, depende del negocio:

1. Reprocesarlos manualmente
   * Tener un servicio/CLI/consumer que lea el DLT y vuelva a intentar procesarlos.
   * Útil si son fallos recuperables (ej. error temporal en un microservicio).

2. Analizarlos y corregir datos
   * Muchas veces el fallo es por datos corruptos (ej. campo nulo inesperado).
   * Entonces un equipo de soporte puede inspeccionarlos, corregir y republicar al topic original.

3. Guardarlos en storage
   * Puedes mover los mensajes del DLT a S3, DB o Elastic para auditoría e investigación.

⚠️ Nota: El DLT no es el fin del mundo, es más bien un lugar seguro para que no se pierdan los mensajes y el sistema siga funcionando.

⁉️ Curiosidad: 
* **DLQ (Dead Letter Queue)**: es un término genérico que viene de la mensajería (RabbitMQ, JMS, etc). Es una cola especial donde terminan los mensajes que no pudieron ser procesados con éxito tras varios intentos.

* **DLT (Dead Letter Topic)**: es lo mismo pero en Kafka → un topic donde Spring Kafka mueve los mensajes fallidos cuando usas @RetryableTopic o configuras DLQ manual.

⚠️ **Notas importantes:**

* `@RetryableTopic` crea listeners para los topics de retry y el DLT, por lo que no bloquea el listener original. 
* Si no quieres que Spring cree topics automáticamente, puedes gestionar retry topics y DLT manualmente (más laborioso).

## (Producer) Idempotencia en el productor (evitar duplicados en Kafka)
Cuando se reintenta enviar un mensaje, evita que el broker no almacene duplicados. Kafka tiene soporte nativo para productores idempotentes.

```yml
spring:
  kafka:
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        enable.idempotence: true            # activa idempotencia en el cliente Kafka
        acks: all                           # espera confirmación de todas las réplicas
        retries: 5                          # reintentos del cliente antes de fallar
        max.in.flight.requests.per.connection: 1  # reducir para mantener orden
```

* `enable.idempotence=true` evita que re-envíos resulten en duplicados en el topic.
* `acks=all` + replicación adecuada garantizan durabilidad.
* `max.in.flight.requests.per.connection` controlado para no perder orden en reintentos (recomendable poner 1 para máxima seguridad; con idempotencia Kafka tolera hasta 5 pero depende de tu versión y requisitos).

⚠️ Nota: también se puede configurar programáticamente
```java
@Bean
public ProducerFactory<String, PedidoEvento> producerFactory(KafkaProperties props) {
    Map<String, Object> configs = new HashMap<>(props.buildProducerProperties());
    configs.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
    configs.put(ProducerConfig.ACKS_CONFIG, "all");
    configs.put(ProducerConfig.RETRIES_CONFIG, 5);
    configs.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 1);
    return new DefaultKafkaProducerFactory<>(configs);
}

@Bean
public KafkaTemplate<String, PedidoEvento> kafkaTemplate(ProducerFactory<String, PedidoEvento> pf) {
    return new KafkaTemplate<>(pf);
}
```

## (Consumer) Idempotencia en el consumidor (deduplicación)
Aunque tengamos un productor idempotente, el consumidor puede recibir el mismo mensaje dos veces (at-least-once). Hay que hacer la etapa efectiva idempotente. Dos estrategias comunes:

1. **Tabla de idempotencia en la BD (simple y robusta)**
Guardas (event_id, processed_at) en una tabla processed_events. Antes de procesar compruebas si ese id ya existe.
```java
public void procesarPedido(PedidoEvento evento) {
    if (processedEventRepository.existsById(evento.getId())) {
        log.info("Evento {} ya procesado → ignorando", evento.getId());
        return; // idempotencia por DB
    }
    // marca como procesado antes o como parte de la transacción DB si es posible
    processedEventRepository.save(new ProcessedEvent(evento.getId(), Instant.now()));
    // luego lógica de negocio (guardar pedido, notificar, ...)
}
```

2. **Cache (Redis) para TTL corto**
Buen enfoque si el almacenamiento de la tabla añade demasiada carga; funciona con TTL (evitar crecer sin control). Cuando procesas un mensaje, guardas su id de evento en Redis con un TTL (ej. 24h). Antes de procesar, miras si esa clave ya existe, si existe significa que ya lo procesaste así que lo ignoras, 
si no existe lo procesas y lo guardas con TTL en Redis.

¿Qué es Redis?
Es una base de datos en memoria, rapidísima, usada mucho como caché. Guarda pares clave-valor (como un HashMap gigante compartido entre servidores).

¿Qué es TTL?
Es el tiempo que vive un dato en cache antes de expirar automáticamente. Ejemplo: guardo una clave con TTL = 24h. Pasado ese tiempo, Redis la elimina solo.

⚠️ Nota: la tabla es más duradera y segura; Redis es más rápido pero volátil.

# Atomicidad entre DB y Kafka: Transactions vs Outbox
Se quiere conseguir que la persistencia en la base de datos y la publicación del evento en Kafka sean atómicas (si uno falla, el otro no quede inconsistente). Hay dos opciones:

1. **Kafka Transactions (usar transacciones Kafka)**
* Spring Kafka permite transacciones con `KafkaTransactionManager` y `kafkaTemplate.executeInTransaction(...)`, y también iniciar transacción en el contenedor (`set transaction-id-prefix`).
* Permite exactly-once flows entre topics y entre consumer→produce (si configuras correctamente).
⚠️⚠️ Nota importante: encadenar transacción DB + transacción Kafka es complejo; Spring tiene ejemplos para “chaining” pero hay que entender limitaciones (ChainedKafkaTransactionManager deprecated, usar contenedor para iniciar la transacción Kafka y @Transactional en el listener para DB).

2. **Transactional Outbox (recomendado en microservicios)**
En vez de escribir directamente a Kafka dentro de la transacción DB, escribes un registro en una tabla `outbox` dentro de la misma transacción que tu entidad de negocio; después un proceso separado (poller o CDC como Debezium) lee la outbox y publica a Kafka. Esto **garantiza atomicidad** entre la entidad y la intención de publicar.

**Flujo outbox (simplificado):**
1. START TX
2. Insert pedido y outbox (payload del evento) en DB
3. COMMIT TX (ahora evento seguro en DB)
4. Publisher (daemon o Debezium) lee outbox y publica a Kafka; marca outbox como enviado
5. Si publish falla, queda en outbox → reintentos/alertas (no hay dual-write)

**Ventajas del outbox**: robusto, evita dual-write.
**Desventajas**: mayor complejidad operativa y latencia (un poller añade delay).

⚠️ Recomendación: Si tu caso requiere fuerte consistencia entre DB y eventos (p. ej. pedidos financieros), implementa Outbox; si es “eventual” y puedes tolerar reintentos/compensaciones, Kafka transactions puede ser suficiente.

# Resumen
* **DLQ + retries**: muy útil para errores irreparables; pero no sustituye el análisis humano (hay que tener procesos para revisar DLQ). 

* **Idempotencia del productor** reduce duplicados, pero no sustituye idempotencia de consumidor si el efecto aplicado al sistema no es idempotente (p.ej. débito en cuenta). 

* **Outbox* *añade complejidad y latencia, pero es el más robusto para garantizar atomicidad DB↔Kafka en microservicios. 

* **Transactions de Kafka** son potentes pero tener DB + Kafka en la misma “transacción” es delicado y exige diseño cuidadoso (usar KafkaTransactionManager cuando sea apropiado).
