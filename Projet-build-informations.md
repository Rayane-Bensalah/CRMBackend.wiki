<div align="center"> 
<h2>Project informations and depedencies</h2>
</div>

## Informations

Our project is a communication platform whose model is based on Slack.

This repo (**[Rayane-Bensalah/CRMBackend](https://github.com/Rayane-Bensalah/CRMBackend)**) is the application layer of the platform, based on an API allowing communication between the different services.

## Depedencies

### Spring Boot Framework

|                       Name | Description                                                                                 | Release                                                   |
| -------------------------: | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| spring-boot-starter-data-jpa | Starter for using Spring Data JPA with Hibernate | 3.2.0 |
| spring-boot-starter-web | Starter for building web, including RESTful, applications using Spring MVC. Uses Tomcat as the default embedded container | 3.2.0 |
| spring-boot-starter-test | Starter for testing Spring Boot applications with libraries including JUnit Jupiter, Hamcrest and Mockito | 3.2.0 |
| spring-boot-maven-plugin | Spring Boot Maven Plugin | 3.2.0|

### PostgreSQL

|                       Name | Description                                                                                 | Release                                                   |
| -------------------------: | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| postgresql | PostgreSQL JDBC Driver Postgresql                                                                       | 42.6.0 |

### H2

|                       Name | Description                                                                                 | Release                                                   |
| -------------------------: | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| h2 | A fast SQL database that can run embedded or a server mode with support for transactions, encryption, full search, etc. Storage can be disk-based or in-memory.                                                                       | 2.2.224 |

### Lombok

|                       Name | Description                                                                                 | Release                                                   |
| -------------------------: | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| lombok | Automatic Resource Management, automatic generation of getters, setters, equals, hashCode and toString | 1.18.30 |
| lombok-mapstruct-binding | Binding for Lombok and Mapstruct, to allow them to cooperate | 0.2.0 |

### Mapstruct

|                       Name | Description                                                                                 | Release                                                   |
| -------------------------: | :------------------------------------------------------------------------------------------ | :-------------------------------------------------------- |
| mapstruct | An annotation processor for generating type-safe bean mappers | 1.5.5.Final |


MapStruct is a code generation library used in Java projects to simplify the process of mapping between different Java bean types. It eliminates the need for boilerplate code and reduces the risk of errors in mapping implementations. Here's a brief presentation of MapStruct:

### What is MapStruct?

**MapStruct** is a Java annotation processor-based code generation library used for mapping between Java bean types. It generates mapping code at compile-time, providing a type-safe and efficient way to handle object-to-object mapping.

### Key Features:

1. **Annotation-Based:** MapStruct relies on annotations to generate mapping code. By adding annotations to your Java beans, you can guide the code generation process.

2. **Compile-Time Generation:** MapStruct performs code generation during the compilation phase, reducing runtime overhead and improving performance.

3. **Type-Safe Mappings:** The generated code ensures type safety, reducing the likelihood of runtime errors in the mapping process.

4. **Customizable:** While MapStruct generates code automatically, it allows customization through custom mappers and lifecycle methods.

5. **Support for Collections:** MapStruct supports mapping between collections, making it easy to handle lists, sets, and maps.

### How to Use MapStruct:

1. **Dependency Setup:**
   - Add the MapStruct dependency to your project's build file (Maven or Gradle).

2. **Annotations:**
   - Add `@Mapper` annotation to the interface where you define your mapping methods.
   - Use `@Mapping` annotation to specify how fields are mapped.

3. **Interface Definition:**
   - Define an interface with abstract methods for mapping between source and target types.

4. **Compilation:**
   - Run the compilation process. MapStruct generates implementation code during this phase.

5. **Usage:**
   - Inject the generated mapper implementation into your code and use it to perform mappings.

### Example:

Here's a simple example to illustrate the basic usage of MapStruct:

```java
@Mapper
public interface CarMapper {
    CarMapper INSTANCE = Mappers.getMapper(CarMapper.class);

    @Mapping(source = "make", target = "manufacturer")
    CarDTO carToCarDTO(Car car);
}
```

In this example, MapStruct will generate the implementation for the `carToCarDTO` method based on the defined mapping rules.

### Conclusion:

MapStruct simplifies the mapping process in Java projects, reducing the need for boilerplate code and ensuring type-safe mappings. It is a valuable tool for developers working with complex object structures and looking to improve code maintainability.
