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