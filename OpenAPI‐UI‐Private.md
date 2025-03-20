## Restricciones de acceso a grupos de la API
Es posible restringir el acceso a los grupos de la API (como la API privada) para que solo puedan acceder ciertos usuarios, basándote en permisos de seguridad, roles o autenticación. Hay varias formas de hacerlo en Spring Security, dependiendo de cómo quieras manejar la seguridad.

## Usar Spring Security para restringir el acceso a la API privada
Puedes configurar la seguridad para que solo los usuarios autenticados y con ciertos roles puedan acceder a los endpoints privados. En este caso, puedes usar Spring Security para proteger esos endpoints.

Ejemplo de configuración para restringir el acceso a los controladores de la API privada:
```java
package com.example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.InMemoryUserDetailsManager;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;

@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/private/**").hasRole("ADMIN") // Solo los usuarios con el rol ADMIN pueden acceder a "/private/**"
                .antMatchers("/public/**").permitAll() // Acceso público para "/public/**"
                .anyRequest().authenticated() // Cualquier otra solicitud requiere autenticación
            .and()
            .formLogin() // Habilita el formulario de inicio de sesión
                .permitAll()
            .and()
            .httpBasic(); // Habilita autenticación básica HTTP
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        // Configura un usuario en memoria con un rol "ADMIN" solo para PRUEBA rápida
        auth.inMemoryAuthentication()
            .withUser(User.withUsername("admin").password("{noop}admin123").roles("ADMIN"))
            .withUser(User.withUsername("user").password("{noop}user123").roles("USER"));
    }
}
```

* **AntMatchers:** La directiva antMatchers("/private/**").hasRole("ADMIN") restringe el acceso a cualquier endpoint bajo el contexto /private/** para que solo los usuarios con el rol ADMIN puedan acceder a ellos.

* **permitAll():** La directiva antMatchers("/public/**").permitAll() permite que cualquier usuario (autenticado o no) pueda acceder a los endpoints bajo /public/**.

* **Autenticación en memoria:** En el método configure(AuthenticationManagerBuilder auth), se configuran usuarios en memoria para PRUEBAS. El usuario admin tiene el rol ADMIN, mientras que el usuario user tiene el rol USER. En producción hay que usar otros métodos de gestión de usuarios.

* **Formulario de inicio de sesión y autenticación básica:** La configuración de formLogin() y httpBasic() habilita el inicio de sesión en un formulario o autenticación básica HTTP.

### Cómo funciona esto con Swagger UI:
* Los endpoints públicos (por ejemplo, /public/**) pueden ser accedidos desde Swagger UI sin necesidad de autenticación.
* Los endpoints privados (por ejemplo, /private/**) serán accesibles solo si el usuario está autenticado y tiene el rol adecuado (ADMIN en este caso). Si el usuario intenta acceder sin estar autenticado o sin el rol correcto, Spring Security denegará el acceso.

