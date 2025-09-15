## ¿Qué es H2 database?
H2 es una base de datos relacional escrita en Java que se utiliza principalmente para desarrollo, pruebas o para aplicaciones embebidas. Es ligera, rápida y fácil de configurar, por lo que es una opción popular para proyectos de pequeño y mediano tamaño.

## Implementación
### Insertar dependencias necesarias
Añadir la siguiente dependencia:
```gradle
dependencies {
    runtimeOnly 'com.h2database:h2:2.1.214'
}
```

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.1.214</version>
    <scope>runtime</scope>
</dependency>

```

### Configuración de properties
Añadimos una configuración básica de las properties que necesita Spring para levantarla.

```yaml
# Archivo para la configuración de la persistencia en memoria con H2
spring:
  datasource:
    url: jdbc:h2:mem:testdb  # H2 en memoria
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
    hibernate:
      ddl-auto: update
    show-sql: true
  h2:
    console:
      enabled: true
      path: /h2-console  # Accesible en http://localhost:8080/h2-console
```

### Acceder a la Consola Web de H2
Una vez que hayas configurado H2 correctamente, puedes acceder a la consola web de H2 para ver los datos, ejecutar consultas y administrar la base de datos.

URL: http://localhost:8080/h2-console (esto asume que tu aplicación está corriendo en el puerto predeterminado 8080)
JDBC URL: jdbc:h2:mem:testdb (este es el URL predeterminado para una base de datos en memoria)
Username: sa
Password: 

###  Uso de H2 con JPA y Repositorios
Si estás usando Spring Data JPA para interactuar con la base de datos, puedes definir tus entidades y repositorios como lo harías con cualquier otra base de datos relacional.