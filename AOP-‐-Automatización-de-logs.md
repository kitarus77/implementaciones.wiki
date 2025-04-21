# ¿Qué es AOP?

AOP (Programación Orientada a Aspectos) es un paradigma de programación que te permite separar ciertos comportamientos o funcionalidades (como la trazabilidad, seguridad, logging, etc.) de la lógica principal de tu aplicación. Con AOP, puedes definir "aspectos" que se ejecutan antes, después o alrededor de métodos específicos sin tener que modificar directamente esos métodos.

# Cómo usar AOP para trazabilidad en Spring Boot

En lugar de llamar manualmente a ciertos servicios dentro de cada uno de los métodos donde se quiere hacer algo, se puede usar AOP para interceptar esos métodos y ejecutar esas operaciones automáticamente.

´´´java

´´´
## Paso 1: Dependencias (build.gradle)
Asegúrate de tener incluida la dependencia de AOP:

´´´gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-aop'
    implementation 'org.springframework.boot:spring-boot-starter'
}
´´´

## Paso 2: Crear la anotación personalizada @AutoLog
´´´java
package com.ejemplo.aop;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface AutoLog {
}
´´´

## Paso 3: Crear el Aspecto
´´´java
package com.ejemplo.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.*;
import org.aspectj.lang.reflect.MethodSignature;
import org.slf4j.*;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class AutoLogAspect {

    private static final Logger logger = LoggerFactory.getLogger(AutoLogAspect.class);

    @Around("@annotation(com.ejemplo.aop.AutoLog)")
    public Object logMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        String methodName = signature.getDeclaringType().getSimpleName() + "." + signature.getName();

        logger.info("🔹 Entrando en: {}", methodName);

        try {
            Object result = joinPoint.proceed();
            logger.info("✅ Terminó correctamente: {}", methodName);
            return result;
        } catch (Throwable ex) {
            logger.error("❌ Excepción en: {}", methodName, ex);
            throw ex;
        }
    }
}
´´´

## Paso 4: Usar la anotación en un servicio
´´´java
package com.ejemplo.servicio;

import com.ejemplo.aop.AutoLog;
import org.springframework.stereotype.Service;

@Service
public class MiServicio {

    @AutoLog
    public void hacerAlgo() {
        System.out.println("Ejecutando lógica de negocio...");
    }

    @AutoLog
    public void lanzarExcepcion() {
        throw new RuntimeException("Error forzado");
    }
}
´´´