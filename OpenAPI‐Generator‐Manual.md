## Conceptos para la definición del archivo openApi.yaml

## Partes del archivo de especificación de la API
### Sección de información
Esta sección es para la definición de la documentación de la API.
´´´yaml
openapi: 3.0.1    # Versión openApi
info:
  title: Hello World API    #  Nombre de la API
  description: API para saludar al mundo    # Descripción de la API
  version: "1.0.0"    # Versión de la API

´´´

### Sección paths
La sección paths describe todos los endpoints disponibles en la API. Cada endpoint se asocia con un método HTTP (GET, POST, PUT, DELETE, etc.) y sus detalles, como los parámetros de entrada, las respuestas y los códigos de estado.

```yaml
paths:
  /hello:
    get:    # Métodos HTTP disponibles para ese endpoint.
      summary: Devuelve un saludo    # Una breve descripción de lo que hace el método.
      operationId: getHelloWorld     # Un identificador único para la operación, que se puede usar en el código generado.
      responses:    # Define las posibles respuestas que puede devolver el servidor para esa operación.
        '200':      # El código de estado de la respuesta.
          description: Respuesta exitosa    # Descripción de la respuesta.
          content:    # El tipo de contenido (como application/json) y el esquema de la respuesta.
            application/json:
              schema:    # Define los modelos de datos utilizados en las respuestas o solicitudes.
                type: object
                properties:
                  message:
                    type: string
                    example: "Hello, World!"
```

Adicionalmente a estos elementos básicos podemos encontrar otros como:
```yaml

```