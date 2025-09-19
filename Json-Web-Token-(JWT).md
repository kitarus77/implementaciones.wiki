# ¿Qué es?

Un JWT es un token en formato JSON firmado que contiene la información del usuario autenticado. Es un simple string codificado en Base64 dividido en tres partes:

`header.payload.signature`

Ejemplo:
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJqb2huLmRvZSIsInJvbGVzIjpbIlVTRVIiXX0.xxxxxxxx`

# ¿Qué contiene?

1. **Header**: indica el algoritmo de firma (ej: HS256).
2. **Payload (carga útil)**: datos del usuario (ej: sub: "john.doe", roles: ["USER"]) y claims como fecha de expiración.
3. **Signature**: una firma digital para garantizar que el token no fue manipulado.

# Cómo funciona el flujo

1. El usuario se autentica (con usuario/contraseña, OAuth, etc.).
2. El servidor genera un JWT firmado y se lo devuelve al cliente.
3. El cliente guarda ese JWT (normalmente en LocalStorage, SessionStorage o una cookie sin estado).
4. En cada request, el cliente manda el JWT en la cabecera Authorization: Bearer <token>.
5. El servidor valida la firma y la expiración → y extrae del JWT la identidad y roles del usuario.

`No hace falta buscar nada en memoria del servidor, porque toda la info del usuario está en el propio token.`

# Diferencia con sesiones clásicas
| Característica | Sesión clásica `HttpSession` | JWT |
| -------------- | ---------------------------- | --- |
| Dónde se guarda el estado | En el servidor (SecurityContext asociado al `JSESSIONID`) | En el token, en el cliente |
| Qué contiene la cookie | Solo un ID de sesión| Puede usarse una cookie, pero el JWT contiene la info |
| Escalabilidad | Difícil en clústeres (hay que replicar sesiones entre nodos) | Muy fácil, cualquier nodo valida el JWT sin compartir memoria|
| Seguridad | Muy segura (datos no viajan en cada request, solo el ID) | Depende de la protección del token; si alguien lo roba, puede usarlo hasta que expire|
| Revocación | Fácil (invalidar la sesión en el servidor) | Más difícil (hay que usar listas negras o acortar el exp) |

⚠️`No confíes en el JWT sin validarlo siempre en el backend`⚠️

⚠️`No expongas la clave secreta en el frontend nunca.`⚠️

⚠️`Ponle un tiempo de vida corto (exp) para minimizar riesgos si alguien roba el token.`⚠️

⚠️`Si necesitas revocar accesos antes de que caduque el token, tendrás que llevar un control extra (listas negras, refresh tokens, etc.).`⚠️

# Flujo 
## 1. Login inicial

1. El cliente envía credenciales (username/password) al endpoint de login (/auth/login).
2. El servidor valida al usuario (contra BBDD, LDAP, lo que tengas).
3. Si es válido, el servidor genera:

    * Access Token (JWT) → corto plazo (ej: 15 min).
    * Refresh Token (JWT o random string) → largo plazo (ej: 7 días).

4. Devuelve ambos tokens al cliente:

    * El access token suele ir en la respuesta (y luego se usa en Authorization: Bearer ...).
    * El refresh token normalmente se guarda en una cookie HttpOnly para mayor seguridad.

## 2. Acceso a recursos

1. El cliente manda el access token en la cabecera:

`Authorization: Bearer <access_token>`

2. El backend valida:

    * La firma del token.
    * Que no esté expirado (exp).
    * Roles/authorities que correspondan.

3. Si es válido → acceso concedido.

## 3. Expiración del Access Token

* Como el access token dura poco (15 min por ejemplo), llegará un momento en que caduque.
* El cliente recibe un 401 Unauthorized.

## 4.Refresh del token

1. El cliente hace una petición a /auth/refresh enviando el refresh token (en cookie HttpOnly o en body/headers).
2. El servidor valida el refresh token:

    * Que sea válido y no esté caducado.
    * Que no esté revocado (si lo guardas en BBDD/lista blanca).

3. Si es válido:

    * Genera un nuevo access token.
    * Opcional: también un nuevo refresh token (rotación de refresh tokens, muy recomendada).

4. Devuelve los nuevos tokens al cliente.

## 5. Logout

* El cliente hace logout → el servidor invalida el refresh token en BBDD (lista negra o marca como revocado).
* El access token no se puede invalidar al instante (es stateless), pero al ser de vida corta deja de ser válido enseguida.

## 🔝 Buenas prácticas
✅ Access token corto → 5-15 min de vida.<br>
✅ Refresh token largo → 1-30 días.<br>
✅ Guardar access token en memoria (no en localStorage si puedes evitarlo, mejor en un state de app).<br>
✅ Guardar refresh token en cookie HttpOnly + Secure (para evitar robo por JS).<br>
✅ Rotación de refresh tokens → cada vez que refrescas, emites uno nuevo y revocas el anterior.<br>
✅ Revocación en servidor → mantener refresh tokens en BBDD y marcarlos como revocados en logout o si hay compromiso.<br>
✅ Firma segura → usar RSA/ECDSA (clave privada para firmar, pública para validar) o al menos HS256 con un secreto fuerte.<br>

## ♻️ Resumen del ciclo

1. Login → access (15min) + refresh (7 días).
2. Peticiones → usan access.
3. Access expira → usar refresh para obtener uno nuevo.
4. Refresh expira → volver a loguearse.
5. Logout → invalidar refresh.

## [ ➡️ Ir a la implementación de JWT y Spring Security](https://github.com/kitarus77/implementaciones/wiki/JWT-%E2%80%90-Spring-Security)