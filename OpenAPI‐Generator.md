## ¿Que es OpenAPI Generator?
OpenAPI Generator es una herramienta que genera automáticamente código a partir de un archivo de especificación OpenAPI (Swagger). Te permite crear controladores, modelos, clientes HTTP y documentación, reduciendo el esfuerzo manual al desarrollar APIs. Te ayuda a evitar escribir código repetitivo, asegurando que las definiciones de API sean consistentes entre el backend y el frontend.

## Implementación básica
### Definir la API en un archivo OpenAPI
El archivo yaml de OpenAPI define la especificación de la API, incluyendo los endpoints, parámetros, respuestas y más. Este es un ejemplo muy básico de un Hello World, el cual a priori no parece tener mucho sentido complicarse tanto, pero si disponemos de una API con muchos endpoints por un lado nos ahorramos toda esa generación de código y por otro los controllers quedan aislados de la lógica de negocio.

Este archivo lo incluimos a nivel de las properties:<br>
![image](https://github.com/user-attachments/assets/1d2e615b-0682-497a-b9de-84605ef5aff6)

```yml
openapi: 3.0.1
info:
  title: Hello World API
  version: "1.0.0"
  description: API simple que devuelve un mensaje de saludo
paths:
  /hello:
    get:
      summary: Devuelve un mensaje de saludo
      operationId: getHelloWorld
      responses:
        '200':
          description: Respuesta exitosa
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: "Hello, World!"
```
Para ampliar la información sobre el archivo de definición de la API, consultar en la sección [definición del archivo openApi.yaml](https://github.com/kitarus77/implementaciones/wiki/OpenAPI%E2%80%90Generator%E2%80%90Definicion)

## Configurar el archivo build.gradle
### Añadir el plugin de openApi generator
En el archivo build.gradle añadir dentro de la sección de plugins la siguiente linea

```gradle
plugins {
    id 'org.openapi.generator' version '7.8.0'
}
```

## Añadir las dependencias necesarias

```gradle
dependencies {
    // OpenApi generator
    implementation 'org.openapitools:jackson-databind-nullable:0.2.1'
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.8.5'
    implementation 'javax.servlet:javax.servlet-api:4.0.1'
    implementation 'javax.annotation:javax.annotation-api:1.3.2'
    implementation 'javax.validation:validation-api:2.0.1.Final'
}
```

### Añadir una función para la configuración de openApi generator

```gradle
openApiGenerate {
    generatorName = 'spring'
    inputSpec = "$projectDir/src/main/resources/openApi.yml"
    apiPackage = 'com.example.implementations.api'
    modelPackage = 'com.example.implementations.model'
    //supportingFilesToGenerate = ['ApiUtil.java']
    configOptions = [
            delegatePattern: 'true',
            useSpringBoot3: 'true'
    ]
}
```

### Añadir la task para lanzarla

```gradle
tasks.register('generateOpenApi', org.openapitools.generator.gradle.plugin.tasks.GenerateTask) {
	group = 'build'
	description = 'Genera el código OpenAPI de servidor'
	inputSpec = "$projectDir/src/main/resources/openApi.yml"
	generatorName = 'spring'
	outputDir = "$buildDir/generated"
	apiPackage = 'com.example.implementations.api'
	modelPackage = 'com.example.implementations.model'
	configOptions = [
			delegatePattern: 'true',
			useSpringBoot3: 'true'
	]
}
```

### Asegurar que la tarea generateOpenApi se ejecute antes de compilar, procesar recursos y empaquetar
```gradle
compileJava.dependsOn tasks.named('generateOpenApi')
processResources.dependsOn tasks.named('generateOpenApi')
build.dependsOn tasks.named('generateOpenApi')
bootJar.dependsOn tasks.named('generateOpenApi')
bootRun.dependsOn tasks.named('generateOpenApi')
```

### Configuración para compilar el código generado y los recursos

```gradle
sourceSets {
    main {
	java.srcDir "$buildDir/generated/src/main/java"
	resources.srcDir "$buildDir/generated/src/main/resources"
    }
}
```

### Declarar la clase de inicio de spring

```gradle
springBoot {
    mainClass = 'com.example.implementations.ImplementationsApplication'
}
```

## Uso de openapi generator
Para el uso de openapi generator se ha preparado una documentación específica que puedes consultar en el siguiente enlace, [guía de uso de openapi generator](https://github.com/kitarus77/implementaciones/wiki/OpenAPI%E2%80%90Generator%E2%80%90Uso)