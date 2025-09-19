# ¿Qué es una sesión?
En términos generales, una sesión es un mecanismo que permite mantener el estado entre el cliente (navegador, app, etc.) y el servidor después de que el usuario se autentica.

* HTTP por sí mismo es sin estado (cada petición es independiente).
* Para que un usuario no tenga que autenticarse en cada request, se guarda cierta información en una sesión.

En Java/Spring, esa sesión normalmente se asocia a un `HttpSession` (un objeto de la Servlet API).

# ¿Cómo lo usa Spring Security?

Cuando un usuario se autentica (por ejemplo, con un login con usuario/contraseña):

1. Spring Security valida las credenciales.
2. Crea un objeto de autenticación (Authentication) con los detalles del usuario.
3. Ese objeto se guarda en el SecurityContext.
4. El SecurityContext se asocia a la sesión (HttpSession).

**Resultado**: mientras la sesión esté activa, Spring Security sabe qué usuario está autenticado y con qué roles/authorities.

# ¿Dónde se guarda esa información?

* En memoria del servidor: el SecurityContext se guarda dentro de la sesión HTTP del servidor (clásico en aplicaciones con JSP, Thymeleaf, etc.).
* En cookies (JSESSIONID): el navegador recibe una cookie con el identificador de la sesión.
* Cuando el cliente hace otra petición, envía esa cookie → el servidor recupera el SecurityContext correspondiente.

# Opciones de configuración en Spring Security

En Spring Boot 3 / Spring Security 6 puedes controlar el manejo de sesiones en tu config con algo como:
```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
    );
```

Donde los modos posibles son:

* ALWAYS → siempre crea una sesión.
* IF_REQUIRED → crea solo si hace falta (por defecto).
* NEVER → nunca crea sesión, pero usa una existente.
* STATELESS → no usa sesiones (típico en APIs REST con JWT o tokens).

# Ejemplos de uso

* **Aplicaciones web tradicionales (con login y logout)**:
Se mantiene sesión en el servidor. El usuario inicia sesión una vez y navega autenticado.
* **APIs REST modernas**:
Normalmente se usa STATELESS → cada request lleva un JWT o token en vez de depender de sesiones de servidor.

# Flujo
## 1. Inicio de sesión

* El usuario mete usuario/contraseña en un formulario (o lo que tengas configurado).
* Spring Security valida las credenciales.
* Si son correctas, crea un objeto Authentication con:

    * El username
    * Sus roles/authorities
    * Otros detalles (IP, nombre, etc.)

Ese Authentication se guarda en el SecurityContext.

## 2. Asociación con la sesión

* Spring crea o usa una HttpSession (dependiendo de tu configuración).
* Guarda el SecurityContext dentro de esa sesión.
* El servidor le devuelve al navegador una cookie JSESSIONID (o el nombre que definas).

    * El valor de esa cookie es solo un ID (por ej: F8A3C9D0E12AB34XYZ...).
    * No contiene los datos del usuario en sí.

## 3. Peticiones posteriores

* El navegador, en cada request al mismo dominio, envía automáticamente la cookie JSESSIONID.
* El servidor ve ese ID, busca la HttpSession asociada en su memoria y recupera el SecurityContext.
* Gracias a eso, Spring Security ya sabe quién es el usuario sin pedirle credenciales otra vez.