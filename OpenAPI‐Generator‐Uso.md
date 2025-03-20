## Generar archivos
Con la configuración que hemos puesto estamos utilizando el patrón delegate. Con esto conseguimos que los controllers queden totalmente autogenerados y accesibles, por lo que solo tendremos que Implementar ese Delegate dentro de un @Service para empezar con la lógica de negocio. Para ello bastará con construir la aplicación, esto generará todos los archivos necesarios autogenerados dentro de la carpeta build de la aplicación.

![image](https://github.com/user-attachments/assets/6e41ab38-7b2d-4936-9a47-2ea4ff49aa13)

## Implementar el Delegate
Como mencionamos anteriormente, todo lo relacionado con el manejo del controlador está completamente automatizado. Por lo tanto, solo necesitamos preocuparnos por crear un Service que extienda de nuestro Delegate (el cual podemos encontrar en la carpeta "build"). 

Una vez creado el Service, debemos sobrescribir el método de este Delegate, ya que se trata de una interfaz con un método declarado como default. Para hacerlo, podemos utilizar el IDE, haciendo clic derecho y seleccionando la opción Generate > Override Methods (según el IDE, esta opción puede variar).

A continuación se presenta un ejemplo de creación de un Service implementando un Delegate:
```java
import com.example.implementations.api.HelloApiDelegate;    # Clase autogenerada en la carpeta build
import com.example.implementations.model.GetHelloWorld200Response;    # Clase autogenerada en la carpeta build

import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;

@Service
public class HelloWorldService implements HelloApiDelegate {

    @Override
    public ResponseEntity<GetHelloWorld200Response> getHelloWorld() {
        GetHelloWorld200Response response = new GetHelloWorld200Response();
        response.setMessage("¡Hola, Mundo!");
        return ResponseEntity.ok(response);
    }
}
```