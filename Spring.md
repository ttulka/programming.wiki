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

## References
- Enríquez, Salazar: Software Architecture with Spring 5.0