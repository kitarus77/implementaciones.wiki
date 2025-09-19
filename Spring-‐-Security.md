# Conceptos básicos de Spring Security

## Autenticación

* Responde a la pregunta: ¿Quién eres tú?
* Es el proceso de verificar la identidad de un usuario (usuario/contraseña, token, certificado, etc.).

## Autorización

* Responde a la pregunta: ¿Qué puedes hacer?
* Una vez autenticado, se revisa si tienes permisos para acceder a un recurso o ejecutar una acción.

## SecurityContext

* Es como una "caja" que guarda la información de seguridad actual (el Authentication del usuario autenticado).
* Vive en el hilo de ejecución y se puede acceder desde cualquier parte de la aplicación.

## Authentication

* Objeto central que representa al usuario autenticado.
* Contiene:

    * Principal → quién es (normalmente el username o los datos del usuario).
    * Credentials → credenciales usadas (ej. contraseña o token).
    * Authorities → roles o permisos concedidos.

## AuthenticationManager

* Responsable de procesar la autenticación.
* Recibe un Authentication con credenciales sin verificar y devuelve otro Authentication autenticado.
* Usa uno o varios AuthenticationProvider.

## AuthenticationProvider

* Estrategia concreta para validar credenciales.
* Ejemplos:

    * DaoAuthenticationProvider (usuario/contraseña con base de datos).
    * JwtAuthenticationProvider (validar un JWT).
    * OAuth2LoginAuthenticationProvider (cuando el login viene de Google, GitHub, etc.).

## Filter Chain (Cadena de Filtros)

* Spring Security está montado sobre filtros de Servlet.
* Cada filtro intercepta la petición y decide:

    * ¿Está autenticado?
    * ¿Tiene permisos?
    * ¿Dejo pasar o redirijo al login?

* Ejemplos:

    * UsernamePasswordAuthenticationFilter
    * OAuth2LoginAuthenticationFilter
    * BearerTokenAuthenticationFilter

## GrantedAuthority / Roles

* Son permisos asociados al usuario (ROLE_ADMIN, ROLE_USER).
* Spring Security los usa en anotaciones como @PreAuthorize("hasRole('ADMIN')").

