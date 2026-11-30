# Spring Boot Cognitive Skills assessment

https://github.com/Shahariar6172/spring-boot-cognitive-skills-assessment

Q1. Main class

The main class lacks the `@SpringBootApplication` annotation. Therefore Spring will not scan nor auto-configure. It also lacks the import for `SpringApplication` so the code also will not compile.

Spring forms an empty context. There are no beans and no web server. Therefore it is not functioning as a Spring Boot application.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
public static void main(String[] args) {
SpringApplication.run(DemoApplication.class, args);
}
}
```

Q2. Stereotype annotations

Although `OrderService` has `@Repository`, as it is a service it should have `@Service`. `OrderRepository` is unannotated so Spring never creates a bean for it.

As a result, `@Autowired` cannot find an `OrderRepository` bean and so throws a `NoSuchBeanDefinitionException`.

```java
@Service
public class OrderService {

@Autowired
private OrderRepository orderRepository;

public List<Order> findAll() {
return orderRepository.findAll();
}
}

@Repository
public class OrderRepository {
public List<Order> findAll() { return new ArrayList<>(); }
}
```

Q3. Dependency injection

Following construction, Spring will then inject the `gateway`. Within the constructor therefore, `gateway` is still `null`. Invoking `gateway.init()` results in a `NullPointerException`. Spring then encloses this in a `BeanCreationException`.
There are two solutions:

1. Injection via a constructor. Inject the gateway so that it is available for use in the constructor body.

```java
@Service
public class PaymentService {

private final PaymentGateway gateway;

public PaymentService(PaymentGateway gateway) {
this.gateway = gateway;
gateway.init();
}
}
```

2. Injection via `@PostConstruct`. Continue with field injection, but place the `init()` call within a method that executes POST-injection.

```java
import jakarta.annotation.PostConstruct;

@Service
public class PaymentService {

@Autowired
private PaymentGateway gateway;

@PostConstruct
public void setup() {
gateway.init();
}
}
```

Q4. Dependency injection - multiple options

There are two `Notifier` beans - `emailNotifier` and `smsNotifier`. However, `AlertService` only requires one. Spring is unable to decide which one to use. As such, at application start-up, a `NoUniqueBeanDefinitionException` is raised.

Solution 1: Inject the `@Primary` bean. Spring will default to using this.

```java
@Primary
@Component
public class EmailNotifier implements Notifier {
public void send(String msg) { /* email */ }
}
```

Solution 2: Insert the `@Qualifier` annotation at the injection site. This enables selection of a particular bean for this class.

```java
@Service
public class AlertService {
private final Notifier notifier;

public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
this.notifier = notifier;
}
}
```

Q5. Inversion of control (IoC) – bean creation

Whilst `new AppConfig().dataSource()` manually instantiates an object, the container does not generate or share objects. This breaches IoC principles.

Each time this line is executed, a new instance of both `AppConfig` and `DataSource` is created. As such, the singleton nature of `@Bean` is not respected and potentially numerous connection pools may be formed.

Allow Spring to inject the bean via the constructor.

```java
@Service
public class ReportService {

private final DataSource dataSource;

public ReportService(DataSource dataSource) {
this.dataSource = dataSource;
}

public void run() {
// use dataSource
}
}
```

Q6. Java persistence API (JPA)
Issues include:

1. The `email` field is missing a semicolon and so will not compile.
2. The `id` field lacks an `@Id`. Consequently, JPA raises an error - 'No identifier specified for entity: Student'.
3. Furthermore, `id` does not have an `@GeneratedValue`. Therefore the database will not populate it.
4. Also, there is no import for `jakarta.persistence`.

```java
import jakarta.persistence.*;
@Entity

public class Student {

@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

private String name;
@Column(name = "email")
private String email;
public Student() {}
// getters and setters
}
```
Q7. Java persistence API (JPA) - repository
Issues are:
1. `StudentRepository` is a class. It should however be an interface as Spring Data produces the implementation.
2. The second generic argument for `JpaRepository` is missing. Two generic arguments are required.
3. The `Student` class does not contain an `age` field so there is no value to compare within the query.
4. Although `findByNameAndAge` has a `name` parameter, the name also seeks an age. Thus only one parameter is provided for two values.
```java
// Add this field to Student.java
private int age;
// Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
List<Student> findByNameAndAge(String name, int age);
}
```
Q8. JDBC
Here, `city` is directly concatenated into the SQL string. If, for example, the input is `' OR '1'='1`, then all rows will be returned. This is an instance of SQL injection. Moreover, the code does not close the `Connection`, `Statement` and `ResultSet` objects and so resources are leaked.
The simplest solution is to utilise Spring’s `JdbcTemplate`. It substitutes values for `?` and automatically closes objects.
```java
@Repository
public class UserDao {
private final JdbcTemplate jdbcTemplate;
public UserDao(JdbcTemplate jdbcTemplate) {
this.jdbcTemplate = jdbcTemplate;
}
public List<String> getNames(String city) {
return jdbcTemplate.queryForList(
"SELECT name FROM users WHERE city = ?", String.class, city);
}
}
```
Should raw JDBC be required, a `PreparedStatement` can be used along with try-with-resources. Again, all objects are automatically closed.
```java
public List<String> getNames(String city) throws SQLException {
String sql = "SELECT name FROM users WHERE city = ?";
List<String> names= new ArrayList<>();
try (Connection conn = DriverManager.getConnection(url, user, pass);
PreparedStatement ps = conn.prepareStatement(sql)) {
ps.setString(1, city);
try (ResultSet rs = ps.executeQuery()) {
while (rs.next()) {
names.add(rs.getString("name"));
}
}
}

return names;
}
```
Q9. REST API - controller
Issues are:
1. `@Controller` is for classes that return views. As this class returns data, `@RestController` should be used. Failure to do this means that Spring interprets `User` as a view name.
2. There is no `@PathVariable` for `getUser`. Consequently, `id` is interpreted as a request parameter. As a result, for `GET /api/users/5`, `id = null`.
3. Likewise, `create` lacks `@RequestBody`. Hence, Spring does not parse the JSON data and assign it to `user`.
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
@Autowired
private UserService userService;

@GetMapping("/{id}")
public User getUser(@PathVariable Long id) {
return userService.findById(id);
}
@PostMapping
public User create(@RequestBody User user) {
return userService.save(user);
}
}
```
Q10. REST API - HTTP and error management
Issues include:
1. Optional parameter. When a product is absent, `findById(id).get()` results in a `NoSuchElementException`. Whereas the client should receive a 404 status, it receives a 500.
2. Incorrect HTTP verb and path. `POST /delete/{id}` is not in the spirit of REST. Instead, use `DELETE /{id}`.
3. Status codes. Deleting a product results in a `200 OK` response along with a string. It should however return a `204 No Content`. Likewise, where a product is Not Found, a `404 Not Found` status should be sent.
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
@Autowired
private ProductRepository repo;
@GetMapping("/{id}")
public Product get(@PathVariable Long id) {
return repo.findById(id)
.orElseThrow(() -> new ResponseStatusException(
HttpStatus.NOT_FOUND, "Product not found"));
}
@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)
public void delete(@PathVariable Long id) {
if (!repo.existsById(id)) {
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found");
}
repo.deleteById(id);
}
}
```
