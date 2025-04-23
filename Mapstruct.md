# ¿Qué es Mapstruct?
MapStruct es una librería de Java que te permite generar automáticamente el código necesario para convertir (o mapear) objetos entre distintas clases, por ejemplo, de una entidad del dominio a un DTO y viceversa.

# ¿Cómo implementarlo?
## Añadir las dependencias necesarias
```gradle
dependencies {
    implementation 'org.mapstruct:mapstruct:1.5.5.Final'
    annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.5.Final'
    // Esta solo si se usa lombok
    annotationProcessor 'org.projectlombok:lombok-mapstruct-binding:0.2.0'
}
```

## Creación del Mapper
```java
package com.example.mappers;

import com.example.dtos.UserDto;
import com.example.entities.User;
import org.mapstruct.Mapper;
import org.mapstruct.factory.Mappers;

@Mapper(componentModel = "spring") // importante para que Spring lo detecte como bean
public interface UserMapper {
    UserDto toDto(User user);
    User toEntity(UserDto userDto);
}
```

## Uso del Mapper
```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserMapper userMapper;

    public UserDto getUserDto(User user) {
        return userMapper.toDto(user);
    }
}
```

## Opciones adicionales
### @Mapping(source = "fullName", target = "name")
Permite mapear campos que se llaman diferente entre los dos objetos a mapear.
```java
    @Mapping(source = "fullName", target = "name")
    UserDto toDto(User user);

    @Mapping(source = "name", target = "fullName")
    User toEntity(UserDto dto);
```   

### Listas dentro del mapper
Poniéndolo de la siguiente forma Mapstruct es capaz de mapear objetos y crear listas internas dentro del Mapper.
```java
List<UserDto> toDtoList(List<User> users);
List<User> toEntityList(List<UserDto> dtos);
```

### Ignorar ciertos campos
```java
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdBy", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    TraceEntity toEntity(Trace trace);
```

### Objetos anidados
Ejemplo de un User que tiene un Address, usaremos la propiedad "uses" para indicarle el mapper de ese objeto anidado.
```java
// AddressMapper es un Mapper simple que debemos crear. Se pueden añadir varios separados por ",".
@Mapper(componentModel = "spring", uses = { AddressMapper.class })
public interface UserMapper {

    @Mapping(source = "fullName", target = "name")
    UserDto toDto(User user);

    @Mapping(source = "name", target = "fullName")
    User toEntity(UserDto dto);
}
```

### @AfterMapping
Ejecuta lógica después del mapeo. Casos prácticos para utilizarlo:
1. **Formateo** de campos
Por ejemplo, juntar nombre y apellido o formatear una fecha.
```java
@AfterMapping
default void formatFullName(User user, @MappingTarget UserDto dto) {
    dto.setName(user.getFullName().toUpperCase());
}
```

2. Mapeo **condicional** o con fallback
Si MapStruct no puede mapear automáticamente un valor y tú quieres una lógica por defecto.
```java
@AfterMapping
default void handleMissingEmail(User user, @MappingTarget UserDto dto) {
    if (dto.getEmail() == null) {
        dto.setEmail("no-email@default.com");
    }
}
```

3. **Llamar a servicios** para enriquecer el DTO
Por ejemplo, convertir un ID en un nombre a través de una base de datos o servicio externo. (⚠️ solo si no rompe tu principio de separación de capas).
_Pero si usas Spring, esto requiere que implementes el mapper como abstract class para que te permita inyectar beans._
```java
@Autowired
private UserRoleService userRoleService;

@AfterMapping
default void enrichWithRoleName(User user, @MappingTarget UserDto dto) {
    dto.setRoleName(userRoleService.getRoleNameById(user.getRoleId()));
}
```

4. **Validaciones** post-mapeo
Validar que lo que se ha generado en el DTO cumple ciertas reglas.
```java
@AfterMapping
default void validateDto(@MappingTarget UserDto dto) {
    if (dto.getEmail() != null && !dto.getEmail().contains("@")) {
        throw new IllegalArgumentException("Invalid email format: " + dto.getEmail());
    }
}
```

5. Mapear campos **calculados o derivados**
Por ejemplo, calcular edad a partir de fecha de nacimiento.
```java
@AfterMapping
default void calculateAge(User user, @MappingTarget UserDto dto) {
    if (user.getBirthDate() != null) {
        dto.setAge(Period.between(user.getBirthDate(), LocalDate.now()).getYears());
    }
}
```