# 1. Preparar Google Cloud Console
## 1.1. Requisitos previos

* Cuenta de Google (Gmail) con acceso a Google Cloud Console.

* Proyecto en Google Cloud (puedes crear uno nuevo dentro del flujo).

* Decide si la app será Internal (solo usuarios G Suite en tu organización) o External (cualquiera). Para desarrollo suele bastar con External → Testing (no necesitas verificación si solo añades usuarios de prueba).

## 1.2. Abrir Google Cloud Console

1. Entra en: https://console.cloud.google.com

2. Selecciona (o crea) el Project donde vas a registrar las credenciales (arriba a la izquierda).

## 1.3. Configurar la pantalla de consentimiento (OAuth Consent Screen)

`Obligatorio antes de crear credenciales OAuth.`

1. En el menú lateral ve a APIs & Services → OAuth consent screen.

2. Elige User Type:

    * Internal si solo tu organización (G Suite).

    * External para usuarios generales (elige Testing para dev).

3. Rellena los campos básicos:

    * App name (ej. Gespadel Identity)

    * User support email (tu email)

    * Developer contact email (tu email)

4. En Scopes puedes dejar por defecto (añadiremos openid, email, profile desde Spring).

5. En Test users (si elegiste External/Testing) añade los emails de cuentas Google que usarás para probar (sin esto, los usuarios no podrán iniciar).

6. Guarda y continúa.

`Nota: Si vas a publicar en producción y pides scopes sensibles, Google puede requerir verificación de la app (proceso externo).`

## 1.4. Crear Credentials → OAuth 2.0 Client ID

1. Ve a APIs & Services → Credentials.

2. Click Create Credentials → OAuth client ID.

3. Tipo de aplicación: selecciona Web application.

4. Ponle un nombre.

Authorized redirect URIs — añadir exactamente la URL donde Spring recibirá el callback. Para desarrollo local añade:

`http://localhost:8080/login/oauth2/code/google`


(Si tu frontend usa otro host/puerto o estás detrás de un proxy, añade su redirect correspondiente. La coincidencia debe ser exacta.)

Opcionalmente, si el cliente va a hacer llamadas desde el navegador (PKCE/SPA), añade en Authorized JavaScript origins:

`http://localhost:3000`

(o el dominio de tu frontend)

5. Click Create.
6. Guardarse el Client ID y el secret (puedes descargar el JSON con las credenciales).

# 2. Spring Security
## 2.1. Dependencias
```xml
<!-- Web y seguridad -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- JSON Web Token (JWT) -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.11.5</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.11.5</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.11.5</version>
        <scope>runtime</scope>
    </dependency>

    <!-- Validación de tokens de Google -->
    <dependency>
        <groupId>com.google.api-client</groupId>
        <artifactId>google-api-client</artifactId>
        <version>2.6.0</version>
    </dependency>
```

## 2.2. Configuración de seguridad
Aquí definimos qué endpoints son públicos y cuáles necesitan estar autenticados.
También le decimos a Spring que vamos a usar un filtro personalizado (`JwtAuthFilter`) para revisar si hay un JWT válido en cada request.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;

    // Inyectamos nuestro filtro de JWT
    public SecurityConfig(JwtAuthFilter jwtAuthFilter) {
        this.jwtAuthFilter = jwtAuthFilter;
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                // Deshabilitamos CSRF porque trabajamos con APIs (no con formularios web)
                .csrf(AbstractHttpConfigurer::disable)
                // No guardamos sesión en el servidor, cada request debe traer su token
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        // Este endpoint es público, no requiere JWT
                        .requestMatchers("/auth/google").permitAll()
                        // Todo lo demás requiere autenticación con JWT
                        .anyRequest().authenticated()
                )
                // Antes de procesar los requests, pasamos por nuestro filtro
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
                .build();
    }
}
```

## 2.3. Verificación del token de Google (`GoogleTokenVerifier.java`)

Cuando el frontend nos manda el idToken de Google, aquí comprobamos que sea válido.
Si lo es -> obtenemos los datos del usuario (correo, nombre, etc.).
```java
@Service
public class GoogleTokenVerifier {

    private final GoogleIdTokenVerifier verifier;

    public GoogleTokenVerifier() {
        // Configuramos el verificador con el CLIENT_ID de Google
        this.verifier = new GoogleIdTokenVerifier.Builder(
                new NetHttpTransport(),
                JacksonFactory.getDefaultInstance()
        )
        // 👇 Cambia esto por tu propio CLIENT_ID de Google
        .setAudience(Collections.singletonList("TU_GOOGLE_CLIENT_ID"))
        .build();
    }

    // Verificamos el token y devolvemos los datos del usuario si es válido
    public GoogleIdToken.Payload verify(String idTokenString) throws GeneralSecurityException, IOException {
        GoogleIdToken idToken = verifier.verify(idTokenString);
        if (idToken != null) {
            return idToken.getPayload();
        }
        throw new RuntimeException("Token de Google inválido");
    }
}
```

## 2.4. Servicio para generar y leer JWT (`JwtService.java` o `JWTUtils.java`)

Con este servicio generamos nuestros propios tokens JWT una vez que validamos al usuario con Google.
También podemos leerlos para saber quién está haciendo la petición. Este ya es nuestro propiio token de aplicación y podemos manejarlo como queramos, el siguiente es un ejemplo básico pero puedes ver una mejor implementación en mi tutorial de JWT [JWT Spring Security](https://github.com/kitarus77/implementaciones/wiki/JWT-%E2%80%90-Spring-Security).
```java
@Service
public class JwtService {

    // Cambia esta clave por algo seguro y con al menos 32 caracteres
    private static final String SECRET_KEY = "cambia_esto_por_una_llave_segura_32chars";

    // Generamos un JWT para el usuario
    public String generateToken(String email) {
        return Jwts.builder()
                // Guardamos el email en el campo "subject" del token
                .setSubject(email)
                // Fecha de creación
                .setIssuedAt(new Date())
                // Fecha de expiración (ejemplo: 2 horas)
                .setExpiration(Date.from(Instant.now().plus(Duration.ofHours(2))))
                // Firmamos el token con nuestra clave secreta
                .signWith(Keys.hmacShaKeyFor(SECRET_KEY.getBytes()), SignatureAlgorithm.HS256)
                .compact();
    }

    // Extraemos el email (username) de un token recibido
    public String extractUsername(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(Keys.hmacShaKeyFor(SECRET_KEY.getBytes()))
                .build()
                .parseClaimsJws(token)
                .getBody()
                .getSubject();
    }
}
```

## 2.5. Filtro para validar JWT en cada request (`JwtAuthFilter.java`)

Cada vez que un usuario llama a la API, este filtro revisa si mandó un JWT válido en el header Authorization.
Si es válido → le decimos a Spring que ese usuario está autenticado.

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;

    public JwtAuthFilter(JwtService jwtService) {
        this.jwtService = jwtService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        // Leemos el header "Authorization"
        String authHeader = request.getHeader("Authorization");

        // Si no trae token, seguimos sin autenticar
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        // Sacamos el token quitando el "Bearer "
        String token = authHeader.substring(7);

        try {
            // Extraemos el email guardado en el token
            String username = jwtService.extractUsername(token);

            // Creamos un objeto de autenticación con ese usuario
            UsernamePasswordAuthenticationToken authentication =
                    new UsernamePasswordAuthenticationToken(username, null, List.of());

            // Lo guardamos en el contexto de seguridad de Spring
            SecurityContextHolder.getContext().setAuthentication(authentication);
        } catch (Exception e) {
            // Si el token no es válido → devolvemos 401 (no autorizado)
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }

        // Continuamos con la cadena de filtros
        filterChain.doFilter(request, response);
    }
}
```

## 2.6. Controlador para login (`AuthController.java`)

Este endpoint recibe el idToken de Google, lo valida, y devuelve nuestro JWT propio.
Ese JWT será el que usaremos en todas las llamadas privadas.
```java
@RestController
@RequestMapping("/auth")
public class AuthController {

    private final GoogleTokenVerifier googleTokenVerifier;
    private final JwtService jwtService;

    public AuthController(GoogleTokenVerifier googleTokenVerifier, JwtService jwtService) {
        this.googleTokenVerifier = googleTokenVerifier;
        this.jwtService = jwtService;
    }

    // Endpoint de login con Google
    @PostMapping("/google")
    public ResponseEntity<Map<String, String>> loginWithGoogle(@RequestBody Map<String, String> body) {
        try {
            // 1. El frontend nos manda el idToken
            String idToken = body.get("idToken");

            // 2. Verificamos el token con Google
            var payload = googleTokenVerifier.verify(idToken);

            String email = payload.getEmail();
            String name = (String) payload.get("name");

            // 3. Aquí podrías guardar el usuario en tu base de datos si no existe
            // userService.saveOrUpdate(email, name);

            // 4. Generamos nuestro propio JWT
            String jwt = jwtService.generateToken(email);

            // 5. Lo devolvemos al cliente
            return ResponseEntity.ok(Map.of("jwt", jwt));
        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }
    }
}
```

