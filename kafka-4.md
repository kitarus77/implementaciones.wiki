# ¿Que pasa a partir de Kafka 4?
Es la nueva major release del proyecto Apache Kafka que marca el fin de ZooKeeper → ahora todo va con KRaft. Introduce mejoras en seguridad, estabilidad, rendimiento y administración de metadatos. Es el baseline recomendado para proyectos nuevos.

# Nueva implementación
Para usuarios de SpringBoot la implementación no cambia, pero a la hora de montarlo sí que difiere en algunas cosas que veremos a continuación.

## Docker Compose
### Entorno local
Primero necesitamos generar un CLUSTER_ID, esto se hace mediante el comando siguiente:
```bash
docker run --rm confluentinc/cp-kafka:8.0.0 kafka-storage random-uuid
```
⚠️ Nota: Este CLUSTER_ID tendremos que copiarlo y pegarlo en nuestra VAR de entorno del compose CLUSTER_ID

```yml
version: '3.8'

services:
  kafka:
    image: confluentinc/cp-kafka:8.0.0
    container_name: kafka-local
    ports:
      - "9092:9092"   # Puerto expuesto para que tu app se conecte desde fuera
    environment:
      # Rol del nodo: en local usamos un solo proceso como broker y controller (antigua función de zookeeper)
      KAFKA_PROCESS_ROLES: broker,controller

      # ID único del nodo dentro del clúster
      KAFKA_NODE_ID: 1

      # Definimos el "quorum" de controladores. Aquí solo hay 1 nodo en prod hay 3. Grupo de controladores, tolerancia a fallos, solo 1 líder.
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093

      # Listeners = dónde escucha Kafka (dentro del contenedor)
      # CLIENT → para apps (Spring, productores/consumidores)
      # KRAFT → para la comunicación interna de controladores, mantener metadata sincronizada entre controllers, elegir automáticamente líder...
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,KRAFT://0.0.0.0:9093

      # Advertised listeners = cómo acceden los clientes externos
      # IMPORTANTE: usar localhost si solo lo usas en tu máquina
      KAFKA_ADVERTISED_LISTENERS: CLIENT://localhost:9092

      # Mapeo de alias a protocolos reales
      # Puedes usar SSL, SASL_SSL para entornos seguros
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:PLAINTEXT,KRAFT:PLAINTEXT

      # Alias usado por los controladores
      KAFKA_CONTROLLER_LISTENER_NAMES: KRAFT

      # Listener que usan los brokers entre sí (irrelevante aquí, solo 1 broker)
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT

      # ID único del clúster → debe generarse una vez y mantenerse
      # docker run --rm confluentinc/cp-kafka:8.0.0 kafka-storage random-uuid
      CLUSTER_ID: "abcdefghijklmnopqrstuv"
    volumes:
      - kafka-data:/var/lib/kafka/data # Guardamos el data de kafka en el contenedor dentro de un volumen para evitar errores de permisos con el host
      - ./docker-scripts:/scripts # Enlazamos nuestra carpeta scripts del host con el contenedor para meter scripts de creación d etopics por ejemplo
volumes:
  kafka-data:
```

### Entorno productivo
```yml
version: '3.8'

services:
  kafka1:
    image: confluentinc/cp-kafka:8.0.0
    container_name: kafka1
    ports:
      - "9092:9092"   # cada broker expone un puerto distinto en host
    environment:
      KAFKA_NODE_ID: 1 # cada instancia tiene su ID de nodo
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093 # se ponen todos los nodos
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,KRAFT://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://localhost:9092 # cada nodo tiene su puerto de salida
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:PLAINTEXT,KRAFT:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: KRAFT
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      CLUSTER_ID: "abcdefghijklmnopqrstuv"

  kafka2:
    image: confluentinc/cp-kafka:8.0.0
    container_name: kafka2
    ports:
      - "9094:9092"
    environment:
      KAFKA_NODE_ID: 2
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,KRAFT://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://localhost:9094
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:PLAINTEXT,KRAFT:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: KRAFT
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      CLUSTER_ID: "abcdefghijklmnopqrstuv"

  kafka3:
    image: confluentinc/cp-kafka:8.0.0
    container_name: kafka3
    ports:
      - "9095:9092"
    environment:
      KAFKA_NODE_ID: 3
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,KRAFT://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://localhost:9095
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:PLAINTEXT,KRAFT:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: KRAFT
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      CLUSTER_ID: "abcdefghijklmnopqrstuv"
```

* En el `application.yml` ponemos los tres nodos para producción:
```yml
spring:
  kafka:
    bootstrap-servers: localhost:9092,localhost:9094,localhost:9095
```

### Seguridad SSL o SASL
En producción real se recomienda usar SASL_SSL o SSL.
1. Generar certificados TLS (CA, server cert, client cert).
2. Configurar Kafka con SSL:
```yml
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:SASL_SSL,KRAFT:PLAINTEXT
KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,KRAFT://0.0.0.0:9093
KAFKA_ADVERTISED_LISTENERS: CLIENT://myserver:9092
KAFKA_SSL_KEYSTORE_FILENAME: kafka.server.keystore.jks
KAFKA_SSL_KEYSTORE_CREDENTIALS: server_keystore_creds
KAFKA_SSL_KEY_CREDENTIALS: server_key_creds
KAFKA_SSL_TRUSTSTORE_FILENAME: kafka.server.truststore.jks
KAFKA_SSL_TRUSTSTORE_CREDENTIALS: server_truststore_creds
KAFKA_SSL_CLIENT_AUTH: required
```

3. Configurar autenticación SASL (ejemplo con SCRAM-SHA-512):
```yml
KAFKA_SASL_ENABLED_MECHANISMS: SCRAM-SHA-512
KAFKA_SASL_MECHANISM_INTER_BROKER_PROTOCOL: SCRAM-SHA-512
```

4. En Spring Boot (`application.yml`):
```yml
spring:
  kafka:
    bootstrap-servers: myserver:9092
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: >
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="user"
        password="secret";
```

**Resumen:**
* SSL = encriptación del tráfico.
* SASL = autenticación de usuarios.
* SASL_SSL = ambas cosas (lo más recomendado en producción).

**Ejemplo compose completo:** <br>
Este ejemplo levanta 3 brokers con KRaft, seguridad activada con SASL_SSL (SCRAM-SHA-512), y comentarios en cada paso. <br>
⚠️ Nota: para desarrollo, se usan certificados y usuarios de ejemplo. En producción tendrías que generar certificados válidos con tu CA y usuarios reales.
```yml
version: '3.8'

services:
  # =========================
  # KAFKA BROKER 1 (CONTROLLER + BROKER)
  # =========================
  kafka1:
    image: confluentinc/cp-kafka:8.0.0
    hostname: kafka1
    container_name: kafka1
    ports:
      - "9092:9092"
    environment:
      # Identificación del nodo en el cluster
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      # Lista de controllers del cluster (quorum)
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093

      # ========================
      # LISTENERS Y PROTOCOLOS
      # ========================
      # Definimos listeners para clientes y controladores
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://kafka1:9092
      # Mapeo de protocolos: CLIENT usa SASL_SSL, CONTROLLER usa PLAINTEXT
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:SASL_SSL,CONTROLLER:PLAINTEXT
      # Inter-broker communication
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      # Controller quorum usa CONTROLLER
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER

      # ========================
      # SEGURIDAD (SSL + SASL)
      # ========================
      # Habilitar SASL SCRAM-SHA-512
      KAFKA_SASL_ENABLED_MECHANISMS: SCRAM-SHA-512
      KAFKA_SASL_MECHANISM_INTER_BROKER_PROTOCOL: SCRAM-SHA-512

      # Archivos SSL (se montarían desde ./secrets)
      KAFKA_SSL_KEYSTORE_FILENAME: kafka1.keystore.jks
      KAFKA_SSL_KEYSTORE_CREDENTIALS: kafka1_keystore_creds
      KAFKA_SSL_KEY_CREDENTIALS: kafka1_key_creds
      KAFKA_SSL_TRUSTSTORE_FILENAME: kafka1.truststore.jks
      KAFKA_SSL_TRUSTSTORE_CREDENTIALS: kafka1_truststore_creds
      KAFKA_SSL_CLIENT_AUTH: required

      # ========================
      # CONFIG DE TOPICS
      # ========================
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2

    volumes:
      - ./secrets:/etc/kafka/secrets

  # =========================
  # KAFKA BROKER 2
  # =========================
  kafka2:
    image: confluentinc/cp-kafka:8.0.0
    hostname: kafka2
    container_name: kafka2
    environment:
      KAFKA_NODE_ID: 2
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://kafka2:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:SASL_SSL,CONTROLLER:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_SASL_ENABLED_MECHANISMS: SCRAM-SHA-512
      KAFKA_SASL_MECHANISM_INTER_BROKER_PROTOCOL: SCRAM-SHA-512
      KAFKA_SSL_KEYSTORE_FILENAME: kafka2.keystore.jks
      KAFKA_SSL_KEYSTORE_CREDENTIALS: kafka2_keystore_creds
      KAFKA_SSL_KEY_CREDENTIALS: kafka2_key_creds
      KAFKA_SSL_TRUSTSTORE_FILENAME: kafka2.truststore.jks
      KAFKA_SSL_TRUSTSTORE_CREDENTIALS: kafka2_truststore_creds
      KAFKA_SSL_CLIENT_AUTH: required
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
    volumes:
      - ./secrets:/etc/kafka/secrets

  # =========================
  # KAFKA BROKER 3
  # =========================
  kafka3:
    image: confluentinc/cp-kafka:8.0.0
    hostname: kafka3
    container_name: kafka3
    environment:
      KAFKA_NODE_ID: 3
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093
      KAFKA_LISTENERS: CLIENT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: CLIENT://kafka3:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CLIENT:SASL_SSL,CONTROLLER:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: CLIENT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_SASL_ENABLED_MECHANISMS: SCRAM-SHA-512
      KAFKA_SASL_MECHANISM_INTER_BROKER_PROTOCOL: SCRAM-SHA-512
      KAFKA_SSL_KEYSTORE_FILENAME: kafka3.keystore.jks
      KAFKA_SSL_KEYSTORE_CREDENTIALS: kafka3_keystore_creds
      KAFKA_SSL_KEY_CREDENTIALS: kafka3_key_creds
      KAFKA_SSL_TRUSTSTORE_FILENAME: kafka3.truststore.jks
      KAFKA_SSL_TRUSTSTORE_CREDENTIALS: kafka3_truststore_creds
      KAFKA_SSL_CLIENT_AUTH: required
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
    volumes:
      - ./secrets:/etc/kafka/secrets
```

En tu `application.yml`:
```yml
spring:
  kafka:
    bootstrap-servers: kafka1:9092,kafka2:9092,kafka3:9092
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: >
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="appuser"
        password="apppassword";
```

