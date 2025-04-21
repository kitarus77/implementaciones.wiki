# ¿Qué es AOP?

AOP (Programación Orientada a Aspectos) es un paradigma de programación que te permite separar ciertos comportamientos o funcionalidades (como la trazabilidad, seguridad, logging, etc.) de la lógica principal de tu aplicación. Con AOP, puedes definir "aspectos" que se ejecutan antes, después o alrededor de métodos específicos sin tener que modificar directamente esos métodos.

# Cómo usar AOP para trazabilidad en Spring Boot

En lugar de llamar manualmente a analyticsService dentro de cada uno de los métodos donde se quiere guardar la trazabilidad, se podría usar AOP para interceptar esos métodos y ejecutar dicha trazabilidad automáticamente.

## Paso 1: Configurar el aspecto AOP

Para configurar AOP en la APP se necesitas la anotación @Aspect que define un "aspecto", y @Component para que Spring lo reconozca como un componente de Spring.