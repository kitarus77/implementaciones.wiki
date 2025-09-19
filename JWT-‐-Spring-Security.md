# Dependencias
```xml
<!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Boot Security -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- JJWT API -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.12.0</version>
    </dependency>

    <!-- JJWT Implementation -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.12.0</version>
        <scope>runtime</scope>
    </dependency>

    <!-- JJWT Jackson support -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.12.0</version>
        <scope>runtime</scope>
    </dependency>
```

# Configuración de seguridad
En esta clase vamos a configurar como va a funcionar nuestra aplicación en lo concerniente a seguridad.

```java
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            // STATELESS, no usamos HttpSession, recuerda que es JWT y funciona sin sesiones
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                // Permitimos el acceso al endpoint de autenticación, el resto deben ir ya autenticados
                .requestMatchers("/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            // Se ejecuta primero este filtro, antes que el de UsernamePasswordAuthenticationFilter
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}

```

# JWT Utility
Esta es la clase de utilería donde añadiremos todo lo que sea referente al propio token JWT. Tendremos como mínimo un método para crear el Access Token, otro apra crear el Refresh Token y otro para validar los tokens.

```java
@Component
public class JwtUtil {

    private final String secret = "clave_muy_segura_que_deberia_estar_en_env";
    private final long accessTokenValidity = 15 * 60 * 1000; // 15 min
    private final long refreshTokenValidity = 7 * 24 * 60 * 60 * 1000; // 7 días

    public String generateAccessToken(String username, List<String> roles) {
        return Jwts.builder()
            .setSubject(username)
            .claim("roles", roles)
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + accessTokenValidity))
            .signWith(Keys.hmacShaKeyFor(secret.getBytes()), SignatureAlgorithm.HS256)
            .compact();
    }

    public String generateRefreshToken(String username) {
        return Jwts.builder()
            .setSubject(username)
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + refreshTokenValidity))
            .signWith(Keys.hmacShaKeyFor(secret.getBytes()), SignatureAlgorithm.HS256)
            .compact();
    }

    public Claims validateToken(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(secret.getBytes())
            .build()
            .parseClaimsJws(token)
            .getBody();
    }
}
```

# Filtro JWT
Esta clase es la encargada de coger el token en cada request, validarlo a través de la herramienta que teniamos en utilería y guardar el usuario en el SecurityContext de Spring.

```java
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            String token = authHeader.substring(7);
            try {
                Claims claims = jwtUtil.validateToken(token);
                String username = claims.getSubject();
                List<GrantedAuthority> authorities = ((List<String>) claims.get("roles"))
                        .stream().map(SimpleGrantedAuthority::new).toList();

                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(username, null, authorities);

                SecurityContextHolder.getContext().setAuthentication(authToken);

            } catch (JwtException e) {
                response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                return;
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

# Endpoints de AuthController
En este controlador vamos a crear los endpoints para hacer login, refresh y logout en la aplicación.

```java
@RestController
@RequestMapping("/auth")
@RequiredArgsConstructor
public class AuthController {

    private final JwtUtil jwtUtil;

    @PostMapping("/login")
    public Map<String, String> login(@RequestBody AuthRequest request) {
        // Validación de usuario (simulada)
        if (!request.getUsername().equals("user") || !request.getPassword().equals("123")) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED);
        }

        String accessToken = jwtUtil.generateAccessToken(request.getUsername(), List.of("ROLE_USER"));
        String refreshToken = jwtUtil.generateRefreshToken(request.getUsername());
        // Aquí podrías revocar el anterior refresh token

        return Map.of("accessToken", accessToken, "refreshToken", refreshToken);
    }

    @PostMapping("/refresh")
    public Map<String, String> refresh(@RequestBody Map<String, String> body) {
        String refreshToken = body.get("refreshToken");
        Claims claims = jwtUtil.validateToken(refreshToken);
        String username = claims.getSubject();

        String newAccessToken = jwtUtil.generateAccessToken(username, List.of("ROLE_USER"));
        return Map.of("accessToken", newAccessToken);
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(@RequestBody Map<String,String> body) {
        String refreshToken = body.get("refreshToken");
        refreshTokenRepository.revoke(refreshToken); // ejemplo: marcar como inválido en BBDD
        return ResponseEntity.ok().build();
    }
}
```