<img width="350" height="161" alt="image" src="https://github.com/user-attachments/assets/ac71dbaf-8d41-4263-a4d4-276702860fa9" />

# Reintentos más inteligentes: backoff exponencial y límites
Evita “retry storms” (muchos reintentos simultáneos saturando el sistema). Usar backoff exponencial y un número de intentos razonable.
```yml

```
```java
// Listener que usa non-blocking retries
// @RetryableTopic crea internamente topics de retry
@RetryableTopic(
  attempts = "5",                                  // intentos totales antes de ir a DLT
  backoff = @Backoff(delay = 2000, multiplier = 2) // backoff exponencial (2s,4s,8s,...)
)
@KafkaListener(topics = "pedidos", groupId = "grupo-pedidos")
public void consumirPedidos(PedidoEvento evento) {
    procesarPedido(evento);
}
```

# Retries no-bloqueantes y DLQ (`@RetryableTopic`)
Evita que un mensaje que falla “atasque” el consumidor y permite reintentos controlados sin bloquear el hilo del listener; si los reintentos fallan, el mensaje va a un DLT (dead letter topic / DLQ) para inspección/retención. Spring Kafka ofrece @RetryableTopic para crear automáticamente topics de retry y DLQ. (Disponible desde Spring Kafka 2.7).

```java
// Listener que usa non-blocking retries y DLQ automáticos
// @RetryableTopic crea internamente topics de retry y un DLT con el sufijo que indiques
@RetryableTopic(
  attempts = "5",                                  // intentos totales antes de ir a DLT
  backoff = @Backoff(delay = 2000, multiplier = 2),// backoff exponencial (2s,4s,8s,...)
  dltTopicSuffix = ".DLQ"                          // topic final donde van los mensajes fallidos
)
@KafkaListener(topics = "pedidos", groupId = "grupo-pedidos")
public void consumirPedidos(PedidoEvento evento) {
    // tu lógica de negocio; si lanza excepción, Spring reintenta según la config arriba
    procesarPedido(evento);
}
```

⚠️ **Notas importantes:**

* `@RetryableTopic` crea listeners para los topics de retry y el DLT, por lo que no bloquea el listener original. 
* Si no quieres que Spring cree topics automáticamente, puedes gestionar retry topics y DLT manualmente (más laborioso).

# Ack manual y control de commits (evitar pérdidas/duplicados por commits automáticos)
Con enable-auto-commit=true Kafka puede confirmar offsets antes de que tu lógica termine → pérdida o duplicados. Usando ack manual controlas exactamente cuándo hacer commit del offset (p.e. solo tras procesar con éxito o después de enviar a DLQ).

# Idempotencia en el productor (evitar duplicados en Kafka)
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

# Idempotencia en el consumidor (deduplicación)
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
Buen enfoque si el almacenamiento de la tabla añade demasiada carga; funciona con TTL (evitar crecer sin control).

¿Qué es Redis?

¿Qué es TTL?

⚠️ Nota: la tabla es más duradera y segura; Redis es más rápido pero volátil.

