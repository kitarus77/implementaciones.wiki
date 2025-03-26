## ¿Que es OpenAPI-UI?
Swagger UI (ahora conocido como OpenAPI UI en algunos contextos) es una herramienta que permite visualizar y probar interactivamente las APIs definidas con especificaciones OpenAPI. Es una interfaz gráfica de usuario (GUI) que toma el archivo OpenAPI (YAML o JSON) y genera documentación interactiva para los usuarios, facilitando la comprensión y prueba de los endpoints de la API.

## Características principales de OpenAPI UI (Swagger UI):
1. **Documentación interactiva:** Proporciona una forma visual y amigable de explorar los endpoints de una API, ver sus parámetros, respuestas y ejemplos de uso. Es muy útil para desarrolladores y testers, ya que pueden probar directamente los endpoints sin necesidad de escribir código.

2. **Prueba de endpoints:** Los usuarios pueden interactuar con los endpoints de la API directamente desde la interfaz, enviando solicitudes HTTP (GET, POST, PUT, DELETE, etc.) y viendo las respuestas en tiempo real. Esto es muy útil para depurar o realizar pruebas rápidas.

3. **Soporte para autenticación:** Si la API requiere autenticación (como API Keys, OAuth2, JWT, etc.), Swagger UI permite agregar los tokens o credenciales necesarias para realizar las solicitudes a los endpoints protegidos.

4. **Generación automática:** Swagger UI genera automáticamente la interfaz a partir de la especificación OpenAPI, lo que significa que cualquier cambio en la API (modificación de endpoints, parámetros, respuestas, etc.) se reflejará de inmediato en la interfaz sin necesidad de escribir código adicional.

5. **Facilidad de integración:** Puede integrarse fácilmente en aplicaciones web para exponer la documentación de la API a otros desarrolladores o consumidores de la API. Esto puede ser particularmente útil en entornos de desarrollo y producción.

## Implementación básica
### Añadir al dependencia

```gradle
dependencies {
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.8.5'
}
```

### Añadir clase config
```java
import io.swagger.v3.oas.annotations.OpenAPIDefinition;
import io.swagger.v3.oas.annotations.info.Info;
import org.springframework.context.annotation.Configuration;

@Configuration
@OpenAPIDefinition(
        info = @Info(
                title = "patrones",
                version = "1.0.0",
                description = "Ejemplos de patrones de diseño."
        )
)
public class OpenApiConfig {
}
```

### URL para acceder a Swagger UI:
Por defecto, springdoc-openapi hace que tu documentación esté disponible en la siguiente URL, dependiendo del puerto donde levantas la api:
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

### Personalización de la URL de la documentación OpenAPI:
Si deseas personalizar la ubicación del archivo JSON de OpenAPI, puedes hacerlo con una configuración adicional en tu archivo application.yml.

Por ejemplo, para cambiar la URL de la documentación OpenAPI:
```yaml
springdoc:
  api-docs:
    path: /api-docs
```

Esto hará que el archivo JSON de la documentación de OpenAPI esté disponible en [http://localhost:8080/api-docs](http://localhost:8080/api-docs)

### Crear y Documentar los Endpoints
Ahora puedes comenzar a crear tus controladores y documentarlos utilizando las anotaciones de OpenAPI.

1. Controlador simple en Spring Boot, con la configuración básica de spring openapi-ui es capaz de generar los endpoint en su interfaz sin hacer nada adicional.
2. Documentación adicional usando anotaciones de OpenAPI, con ellas podemos extender el uso de la interfaz como por ejemplo:
```java
package com.ejemplo.api;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class HelloWorldController {

    @Operation(summary = "Obtiene un saludo", description = "Este endpoint devuelve un saludo simple.")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Operación exitosa"),
        @ApiResponse(responseCode = "400", description = "Solicitud incorrecta")
    })
    @GetMapping("/hello")
    public String getHelloWorld() {
        return "Hello, World!";
    }
}
```

### Cambiar la URL de Swagger UI
```yaml
springdoc:
  swagger-ui:
    path: /mi-api.html
```
Esto hará que la OpenAPI-UI esté disponible en [http://localhost:8080/mi-api/index.html](http://localhost:8080/mi-api/index.html)

### Configurar múltiples versiones de la API
Si tienes múltiples versiones de tu API, puedes configurar springdoc-openapi para manejar esto. Por ejemplo:

```yaml
springdoc:
  api-docs:
    groups:
      enabled:
        - public
        - private
```

Esto habilitaría diferentes grupos para documentación, por ejemplo, uno para la versión pública y otro para una versión privada de la API.

Para saber más sobre el uso de grupos y de la restricción de accesos a la API sigue el siguiente enlace, [privatizar partes de la API](https://github.com/kitarus77/implementaciones/wiki/OpenAPI%E2%80%90UI%E2%80%90Private)