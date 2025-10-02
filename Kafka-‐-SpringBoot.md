# ¿Qué es Kafka?
**Apache Kafka** es una plataforma de streaming distribuida diseñada para manejar grandes volúmenes de datos en tiempo real. En términos simples, es un sistema que permite **enviar, recibir y procesar flujos de datos** de manera confiable y escalable. Se utiliza mucho en arquitecturas de microservicios y sistemas de procesamiento de eventos.

## Componentes principales

1. **Producer** (Productor):
Envía mensajes a Kafka. Por ejemplo, un servicio que genera logs o eventos de usuario.

2. **Broker** :
Servidor de Kafka que almacena y gestiona los mensajes. Normalmente se ejecutan varios brokers para formar un cluster y garantizar alta disponibilidad.

3. **Topic** (Tema):
Categoría o canal al que se envían los mensajes. Por ejemplo, un topic puede llamarse ordenes y contener todos los eventos relacionados con órdenes de compra.

4. **Partition** (Partición):
Cada topic se divide en particiones para paralelizar la lectura/escritura y garantizar escalabilidad.

5. **Consumer** (Consumidor):
Lee los mensajes de Kafka. Pueden leer desde el principio del topic o desde donde lo dejaron.

6. **ZooKeeper** (opcional en versiones modernas):
Se usaba para coordinar el cluster, pero Kafka ahora puede funcionar sin ZooKeeper en versiones recientes.

## Características clave

* **Alta tolerancia a fallos**: los datos se replican en varios brokers.
* **Escalabilidad horizontal**: se agregan más brokers para manejar más datos.
* **Procesamiento en tiempo real**: se pueden procesar eventos casi inmediatamente después de que se generan.
* **Persistencia**: los mensajes se almacenan en disco durante un tiempo configurable.

# Implementación (ejemplo event-driven)
Esta implementación estará enfocada en un sistema orientado a eventos (Event-Driven). Para quienes no estén familiarizados con este concepto, aquí tienen un [enlace a la wiki](https://github.com/kitarus77/arquitecturas/wiki/Event-driven) donde explico qué es y cómo se utiliza.

⚠️ Nota: Esta implementación sirve para versiones hasta Kafka 3.7 (no confundir con el tag de la imagen de docker que es diferente). Para nuevos proyectos el baseline debe ser a partir de la nueva versión Kafka 4.0, ya que dejan de soportar Zookeeper y ahora funciona con kRaft. En cuanto a implementación en nuestro código de SpringBoot no tendrá impacto ya que todo es igual, pero a la hora de montar el compose varía. Para montarlo dejo [enlace a la wiki](https://github.com/kitarus77/implementaciones/wiki/kafka-4) donde explico como se monta esta nueva versión.

## 1. Preparar el entorno
Vamos a centrarnos en la implementación, por tanto vamos a utilizar una imagen Docker ya preparada para utilizar kafka. Lo vamos a hacer mediante Docker Compose. Si alguien quiere instalarlo localmente también se puede hacer, incluso hay servicios en la nube también.

### 1.1. docker-compose.yml
⚠️ Nota: Solo para Kafka hasta la version 3.7!!

Creamos un `docker-compose.yml` para levantar Kafka y Zookeeper (orquestador de kafka).
```yml
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.6.1
    container_name: zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:7.6.1
    container_name: kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1 # En LOCAL solo 1, para PRO 3 o más
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1 # cada mensaje en cuantos sitios se guarda, LOCAL -> 1, PRO -> 3

```
Lo levantamos con el siguiente comando (estando en el directorio donde se aloja el archivo que creamos antes):
```sh
docker-compose up -d
```

* **Zookeeper**: mantiene el estado del cluster Kafka.
* **Kafka broker**: donde se guardan y distribuyen los eventos.
* **9092**: el puerto donde se conectarán tus microservicios.

### 1.2. Crear topic con script
Como ejemplo vamos a crear el topic player-events, este será nuestro script de creación de topic:
```bash
docker-compose exec kafka kafka-topics --create \
  --topic player-events \
  --bootstrap-server kafka:9092 \
  --partitions 3 \
  --replication-factor 1 \
  --config cleanup.policy=delete \
  --config retention.ms=604800000 \
  --config max.message.bytes=1048576
```

1. Lo copiamos al contenedor con: `cp ./topic-player-events.sh kafka-local:/tmp/topic-player-events.sh`
2. Asignamos los permisos pertinentes con: `docker-compose exec kafka chmod +x /tmp/topic-player-events.sh`
3. Ejecutamos finalmente el script desde el contenedor con: `docker-compose exec kafka /tmp/topic-player-events.sh`

Una vez creado podemos confirmar que lo hemos creado con el comando:
```bash
docker-compose exec kafka kafka-topics --list --bootstrap-server kafka:9092
```

**Configuraciones de topics más comunes**
| Opción | Valores típicos | Descripción |
| ------ | --------------- | ----------- |
| `--partitions` | 3-6(depende del paralelismo que se quiera) | Permite que varios consumidores procesen eventos en paralelo. Cada key (por ejemplo, `playerId` o `teamId`) mantiene orden dentro de su partición. |
| `--replication-factor` | 2–3 | Garantiza disponibilidad si un broker cae. Para desarrollo 1 basta, producción 2–3. |
| `--cleanup.policy` | delete(borrado según retention) o compact(guarda última version de cada key) | La mayoría de eventos son append-only, no necesitas compactación. Solo borra mensajes antiguos según retención. |
| `--retention.ms` | 7 días o más | Mantener eventos recientes para replays o reconstruir proyecciones. Ajusta según necesidades.|
| `--retention.bytes` | Opcional | Limita el tamaño total del topic para no llenar disco, útil si generas muchos eventos. |
| `--min.insync.replicas` | 1-2 | Para producción: asegura que un write solo se confirma si al menos N réplicas están activas. |
| `--compression.type` | none, gzip o snappy | Reduce espacio y tráfico de red. Snappy es rápido, Gzip comprime más. |
| `--max.message.bytes` | 1 MB–5 MB | Controla tamaño máximo de cada evento. Normalmente 1 MB basta para eventos JSON o Avro de tu dominio. |
| `--unclean.leader.election.enable` | false | Evita perder datos si un broker cae y se elige un líder inconsistente. |

## 2. Añadir dependencias
En tu pom.xml de cada micro:
```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

## 3. Configuración básica de Kafka en Spring
En `application.yml` (se puede traducir a application.properties también:
```yml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: players-service
      auto-offset-reset: earliest # cuando un consumidor entra por primera vez, earliest -> empieza desde el primer mensaje, latest -> desde nuevos mensajes, none -> falla si no hay offset
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer

```

* `bootstrap-servers`: dirección de Kafka (donde escucha).
* `consumer.group-id`: identifica a tu microservicio consumidor.
   * Varios consumidores con el mismo group-id comparten mensajes.
* `serializers/deserializers`: cómo convertir objetos Java a bytes y viceversa. Aquí empezamos con String.

## 4. Crear clase Config
Si gestionamos los topics y cluster desde scripts, la clase KafkaConfig solo necesita definir los beans de Producer y Consumer y la serialización.
```java
@Configuration
public class KafkaConfig {

    @Value("${spring.kafka.bootstrap-servers}")
    private String bootstrapServers;

    // Config del producer
    @Bean
    public Map<String, Object> producerConfigs() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        return props;
    }

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        return new DefaultKafkaProducerFactory<>(producerConfigs());
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }

    // Config del consumer
    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "player-service-group");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        props.put(JsonDeserializer.TRUSTED_PACKAGES, "*"); // paquetes que puede deserializar
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest"); // leer desde el inicio si es la primera vez
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, Object> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        return factory;
    }
}
```

## 4. Crear un productor
Primero tendremos los eventos de dominio, es ideal para event-driven para tenerlos estandarizados.
```java
// Usamos record en Java 21 para inmutabilidad y menos boilerplate.
public record PlayerAppliedEvent(
        String playerId,
        String teamId,
        LocalDateTime appliedAt
) {}
```

Esta clase será la encargada de producir los eventos y enviarselos a Kafka.
```java
@Service
@RequiredArgsConstructor
public class PlayerEventPublisher {

    private final KafkaTemplate<String, PlayerAppliedEvent> kafkaTemplate; // El primer item es la clave (String) y la segunda el evento

    public void publishPlayerAppliedEvent(String playerId, String teamId) {        
        PlayerAppliedEvent event = new PlayerAppliedEvent(playerId, teamId, LocalDateTime.now());
        // Usamos playerId como key ya que garantiza que todos los eventos de ese jugador caigan en la misma partición y conserven el orden.
        kafkaTemplate.send("player.applications", playerId, event);
    }
}
```
* `KafkaTemplate`: la clase de Spring para enviar eventos a Kafka.
* `send(topic, key, value)`: publicamos el evento en el topic player.applications.
* El `key` ayuda a que todos los eventos de un jugador concreto caigan en la misma partición (orden garantizado). Si se usa siempre la misma key, ejemplo `playerId` todos los mensajes de ese jugador siempre estarán en esa partición, así se asegura el orden correcto de mensajes.

## 5. Crear un consumidor
Esta es la clase consumidora del evento en cuestión, estará escuchando el topic.
```java
@Service
public class TeamEventConsumer {

    @KafkaListener(topics = "player.applications", groupId = "team-service")
    public void onPlayerApplied(PlayerAppliedEvent event) {
        System.out.println("Player applied: " + event.playerId() + " → Team: " + event.teamId());
        // Aquí procesas la solicitud (guardar en DB, emitir otro evento, etc.)
    }
}
```
* `@KafkaListener`: anota un método que escucha un topic.
* Cada vez que se publique un evento en `player.applications`, este método se ejecuta.
* `groupId`: cada microservicio debe tener su grupo único para recibir todos los eventos.

## Buenas prácticas para un event-driven con Kafka
1. Define un contrato de eventos
   * En vez de pasar String, puedes usar clases DTO y un serializer JSON (ejemplo con Jackson).
```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class PlayerAppliedEvent {
    private String playerId;
    private String teamId;
}
```
Configura un `KafkaTemplate<String, PlayerAppliedEvent>` y un `JsonSerializer`.
Así evitas strings sueltos y errores de formato.

2. Un topic por agregado principal

    * player-events
    * team-events
    * match-events

3. Versiona los eventos
    * Añade un campo version para evolucionar el contrato sin romper consumidores.

4. Maneja la idempotencia
    * Los eventos pueden duplicarse → usa IDs únicos o revisa si ya procesaste un evento.

5. Dead Letter Queue (DLQ)
    * Si un consumidor no puede procesar un evento → envíalo a topic-dlq.

🆙 Para más detalles de Kafka y entrar en un desarrollo más avanzado del mismo se puede consultar [en el siguiente enlace](https://github.com/kitarus77/implementaciones/wiki/Kafka-%E2%80%90-avanzado).