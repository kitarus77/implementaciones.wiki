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