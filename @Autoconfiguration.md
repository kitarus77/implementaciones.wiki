# ¿Qué es @Autoconfiguration?
`@AutoConfiguration` es específica de Spring Boot 3 y reemplaza al antiguo `@EnableAutoConfiguration` + spring.factories. Su objetivo principal: auto-configurar beans automáticamente si están disponibles ciertas condiciones. 

Spring Boot la carga automáticamente si la librería está en el classpath y está declarada en:
```batch
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```
Se puede combinar con condiciones:

* `@ConditionalOnMissingBean`: solo crea el bean si no existe uno definido por el usuario.
* `@ConditionalOnClass`: solo si cierta clase está en el classpath.
* `@ConditionalOnProperty`: solo si cierta propiedad está activa.

En pocas palabras: `@AutoConfiguration` dice “si estás usando esta librería, automáticamente voy a crear estos beans, pero solo si no los has definido tú”.

```java
@AutoConfiguration
@EnableConfigurationProperties(MyProperties.class)
public class MyAutoConfig {

    @Bean
    public MyService myService(MyProperties props) {
        return new MyService(props.getSomething());
    }
}
```
Ejemplo práctico:

1. Properties que queremos inyectar
```java
@ConfigurationProperties(prefix = "app.kafka")
public class KafkaProperties {

    private String bootstrapServers;
    private String groupId;
    private String topic;

    // getters y setters
}
```

2. Clase de autoconfiguración (Beans que queremos que se carguen automáticamente)
```java
// Estos beans son un ejemplo de Kafka producer
@AutoConfiguration
@EnableConfigurationProperties(KafkaProperties.class)
public class KafkaAutoConfiguration {

    private final KafkaProperties props;

    public KafkaAutoConfiguration(KafkaProperties props) {
        this.props = props;
    }

    @Bean
    public Map<String, Object> producerConfigs() {
        Map<String, Object> propsMap = new HashMap<>();
        propsMap.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, props.getBootstrapServers());
        propsMap.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        propsMap.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        return propsMap;
    }

    @Bean
    public ProducerFactory<String, String> producerFactory() {
        return new DefaultKafkaProducerFactory<>(producerConfigs());
    }

    @Bean
    @ConditionalOnMissingBean
    public KafkaTemplate<String, String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

3. Archivo de carga automática
Hay que crear un archivo en la aplicación para detectar los archivos que deben autoconfigurarse 

```bash
src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Dentro de ese archivo metemos las clases de `@Autoconfigure`
```bash
com.kitarsoft.kafka.config.KafkaAutoConfiguration
```

Con esto ya tenemos preparada la librería para que aquellas aplicaciones que importen dicha librería, esta se auto configure sin necesidad de tener que hacer toda la config en la aplicación de destino.