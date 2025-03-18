## ¿Qué es H2 database?
H2 es una base de datos relacional escrita en Java que se utiliza principalmente para desarrollo, pruebas o para aplicaciones embebidas. Es ligera, rápida y fácil de configurar, por lo que es una opción popular para proyectos de pequeño y mediano tamaño.

##Implementación
### Insertar dependencias necesarias
Añadir al build.gradle la siguiente dependencia:
```gradle
dependencies {
    runtimeOnly 'com.h2database:h2:2.1.214'
}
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

### 