Cuando hablamos de autenticación federada, entramos en el terreno de OAuth2 y OpenID Connect (OIDC).

Aquí la idea es:
Tu aplicación **no valida la contraseña directamente**, sino que confía en un **Proveedor de Identidad (IdP)** como Google, Azure AD, GitHub, Okta, etc.

# Conceptos clave
## OAuth2

* Protocolo de autorización (dar acceso a recursos).
* Roles principales:

    * Resource Owner → el usuario.
    * Client → tu aplicación (Spring Boot).
    * Authorization Server → el IdP (Google, GitHub…).
    * Resource Server → la API protegida que expone datos.

* Flujos principales:

    * Authorization Code Flow (el más común, redirección + código + token).
    * Client Credentials Flow (máquinas a máquinas, sin usuario).

## OpenID Connect (OIDC)

* Extensión de OAuth2 para autenticación (saber quién es el usuario).
* Devuelve un ID Token (JWT con info del usuario).

## Tokens

* Access Token → se usa para acceder a recursos protegidos (API).
* Refresh Token → sirve para renovar access tokens sin volver a loguearse.
* ID Token (en OIDC) → contiene identidad del usuario (nombre, email, etc.).

## Federación

* Significa que tu app confía en otro sistema (IdP) para autenticar.
* Tú no gestionas contraseñas, solo aceptas la identidad validada.

# ¿Cómo lo hace Spring Security?
Spring Security tiene soporte **out of the box** para autenticación federada con spring-security-oauth2-client.

1. Configuras el IdP en application.yml o application.properties:
```xml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: xxx
            client-secret: yyy
            scope: openid,profile,email
        provider:
          google:
            issuer-uri: https://accounts.google.com

```
2. Spring monta automáticamente los filtros:

* OAuth2AuthorizationRequestRedirectFilter → redirige al login de Google.
* OAuth2LoginAuthenticationFilter → recibe el código de autorización y lo intercambia por tokens.

3. El resultado:

El usuario se autentica en Google.

* Google devuelve un **ID Token**.
* Spring Security crea un **OAuth2AuthenticationToken **con la info del usuario y lo guarda en el **SecurityContext**.
* Tu app ya puede hacer:
```java
@GetMapping("/user")
public String user(@AuthenticationPrincipal OidcUser user) {
    return "Hola " + user.getEmail();
}
```

## Flujo del proceso

1. Usuario → Tu App → Redirección a Google
2. Google pide login → Usuario se loguea
3. Google devuelve código → Tu App lo intercambia por Tokens
4. Spring Security guarda la identidad en el contexto
5. Tu App ya sabe quién es el usuario (sin haber pedido contraseña).
