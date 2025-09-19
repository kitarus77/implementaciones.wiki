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

