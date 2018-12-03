## Spring Boot
The idea is to generate a JAR file with all involved dependencies, and then execute the JAR file as a regular Java application.
- Servlet container integration
- Autoconfiguration
- Dependency management

Spring Boot includes an embedded servlet container.

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    } }
```
```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class DemoApplicationTests {
    @Test
    public void contextLoads() { }
}
```

### Avoiding redeployment with developer tools
It is similar to JRebel, but this product is absolutely free:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
</dependency>
```
Once the dependency has been added, you just have to recompile the classes to trigger an application restart. Depending on your IDE configuration, this process will be done either automatically or manually.

## Spring Data
Additional abstraction layer for accessing data storagestorage; it has a bunch of interfaces that you need to extend, in order to take advantage of the built-in functionalities offered by Spring Data. When you extend these interfaces, all of the standard operations surrounding data storage will be ready to use.

Spring Data supports technologies such as relational and non-relational databases, mapreduce frameworks, and cloud-based data services.

```java
@Component
public interface CountryRepository extends CrudRepository<Country, Integer> {
    List<Country> findByName(String name);
}
```
```java
@SpringBootApplication
public class SpringDataDemoApplication {
    @Bean
    InitializingBean populateDatabase(CountryRepository countryRepository) {
        return () -> {
            countryRepository.save(new Country(1, "USA"));
            countryRepository.save(new Country(2, "Ecuador"));
        };
    }
    @Bean
    CommandLineRunner queryDatabase(CountryRepository countryRepository) {
        return args -> {
            countryRepository.findAll().forEach(System.out::println);
            countryRepository.findByName(args[0]).forEach(System.out::println);
        };
    }
    public static void main(String[] args) {
        SpringApplication.run(SpringDataDemoApplication.class,args);
    }
}
```

## References
- Enríquez, Salazar: Software Architecture with Spring 5.0