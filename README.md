**GitHub Repository:** [https://github.com/SAMIUL-01/REPLACE-WITH-YOUR-REPO-NAME](https://github.com/SAMIUL-01/REPLACE-WITH-YOUR-REPO-NAME)

---

# Spring Boot Cognitive Skills Assessment

## Course Information

| Field | Details |
|---|---|
| Course | ICT 3107 and ICT 3108 |
| Assignment | Spring Boot Cognitive Skills Assessment (Open Book Long-CT) |
| Department | Information and Communication Technology (ICT) |
| University | Mawlana Bhashani Science and Technology University (MBSTU) |

## Submitted By

| Field | Details |
|---|---|
| Student Name | Samiul Islam |
| Student ID | IT24011 |

---

## Assignment Overview

The assessment has 10 short code snippets. Each snippet contains one or more mistakes related to Spring Boot. For every question I identified the errors, explained why they happen, named the exception or failure they cause, and wrote a corrected version.

The topics covered are the Spring Boot main class, stereotype annotations, dependency injection, bean ambiguity, Inversion of Control, JPA entity mapping, Spring Data JPA repositories, JDBC, and REST controllers.

**Assumptions used throughout the document**

- Spring Boot 3.x with Java 17 or later, so all persistence and servlet packages use `jakarta.*` instead of `javax.*`.
- Classes that are not shown in the question (`Order`, `Product`, `PaymentGateway`, `UserService`, etc.) already exist and are valid.
- Every class is placed under the package of the main class (`com.example.demo`) or one of its sub-packages, so component scanning can find it.
- A **compile-time error** is reported by the compiler and the project cannot be built. A **runtime error** appears only when the application starts or when a request is handled.

## Learning Objectives

After solving this assignment I should be able to:

1. Explain what `@SpringBootApplication` does and why the main class needs it.
2. Choose the correct stereotype annotation (`@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`) for each layer.
3. Explain how dependency injection works and why field injection is not available inside a constructor.
4. Resolve bean ambiguity with `@Primary` and `@Qualifier`.
5. Explain Inversion of Control and why beans should not be created with `new`.
6. Map a class to a database table with JPA annotations.
7. Write a Spring Data JPA repository with correct generics and derived query methods.
8. Prevent SQL injection and resource leaks in plain JDBC.
9. Build REST endpoints with correct annotations, HTTP methods, and status codes.

---

## Detailed Solutions

### Q1. Framework Basics

**Original code**

```java
package com.example.demo;
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | `@SpringBootApplication` is missing on the class | Runtime |
| 2 | `SpringApplication` is used without importing it | Compile-time |
| 3 | `args` is not passed to `SpringApplication.run()` | Logic problem (compiles, but command-line arguments are ignored) |

**Why These Errors Occur**

`@SpringBootApplication` is a combination of three annotations: `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`. Without it, Spring does not enable auto-configuration and does not scan the package for components. If `spring-boot-starter-web` is on the classpath, Spring Boot tries to create a web server, but no auto-configuration registers a `ServletWebServerFactory` (Tomcat). The startup then fails with an `ApplicationContextException` saying that the web server could not be started because of a missing `ServletWebServerFactory` bean. If no web starter is present, the context starts with nothing in it and the application just exits.

The method signature is `run(Class<?> primarySource, String... args)`. Because `args` is a varargs parameter, `run(DemoApplication.class)` still compiles. However, anything passed from the command line (for example `--server.port=9090`) is silently ignored.

The missing import is a plain compile-time error, since `SpringApplication` is in `org.springframework.boot`.

**Corrected Code**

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

**Explanation**

`@SpringBootApplication` turns on auto-configuration and component scanning for `com.example.demo` and its sub-packages. Passing `args` lets Spring read command-line properties. Now the embedded server starts and the beans are discovered.

---

### Q2. Annotation: Stereotypes

**Original code**

```java
@Repository
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | `@Repository` is placed on `OrderService`, which is a service-layer class | Misuse of annotation |
| 2 | `OrderRepository` has no stereotype annotation, so it is not a Spring bean | Runtime |
| 3 | Imports are missing (`Repository`, `Autowired`, `List`, `ArrayList`) | Compile-time |

**Why These Errors Occur**

Component scanning only registers classes that carry a stereotype annotation (`@Component` or one of its specializations). `OrderRepository` has none, so it is never added to the container. When Spring creates `OrderService`, it cannot find a bean of type `OrderRepository` for `@Autowired`, and startup fails with `UnsatisfiedDependencyException` caused by `NoSuchBeanDefinitionException`.

`@Repository` on `OrderService` does not cause the failure by itself, because `@Repository` is also a `@Component`. But it is semantically wrong. `@Repository` marks the data-access layer and enables persistence exception translation. The business logic class should use `@Service` so the layers are clear.

**Corrected Code**

```java
package com.example.demo.repository;

import com.example.demo.model.Order;
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

```java
package com.example.demo.service;

import com.example.demo.model.Order;
import com.example.demo.repository.OrderRepository;
import java.util.List;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**Explanation**

`@Repository` now marks the data layer and `@Service` marks the business layer, so both classes are registered as beans. The service receives the repository through its constructor. If the project uses Spring Data JPA, `OrderRepository` would instead be an interface extending `JpaRepository<Order, Long>` and would not need `@Repository` (see Q7).

---

### Q3. Dependency Injection

**Original code**

```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;
    public PaymentService() {
        gateway.init();
    }
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | `gateway` is used inside the constructor before it is injected | Runtime (`NullPointerException`) |
| 2 | Field injection with `@Autowired` makes the dependency hidden and hard to test | Design weakness |
| 3 | Imports are missing | Compile-time |

**Why These Errors Occur**

Spring first calls the constructor to create the object. Only after that does it inject the `@Autowired` fields. When the constructor runs, `gateway` still holds its default value `null`, so `gateway.init()` throws a `NullPointerException`. Spring wraps this in a `BeanInstantiationException` and the application fails to start.

**Solution 1: Constructor injection**

```java
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

The dependency arrives as a constructor parameter, so it is already available when the constructor body runs. The field can also be `final`, and `@Autowired` is not needed because the class has a single constructor.

**Solution 2: `@PostConstruct` lifecycle callback**

```java
package com.example.demo.service;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

**Explanation**

A method annotated with `@PostConstruct` is called after the object is created and after dependency injection has finished. At that point `gateway` is not null. In Spring Boot 3 the annotation comes from `jakarta.annotation`, not `javax.annotation`. Solution 1 is usually preferred, because the object can never exist in a half-initialized state.

---

### Q4. Dependency Injection: Ambiguity

**Original code**

```java
public interface Notifier { void send(String msg); }
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) { /* sms */ }
}
@Service
public class AlertService {
    private final Notifier notifier;
    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | Two beans implement `Notifier`, and the constructor parameter does not say which one to use | Runtime at startup |
| 2 | `send()` methods do not use `@Override` | Style problem (not an error, but recommended) |
| 3 | Imports are missing | Compile-time |

**Why These Errors Occur**

Spring injects by type. For `AlertService`, it looks for a bean of type `Notifier` and finds two candidates: `emailNotifier` and `smsNotifier`. It cannot choose one, so it throws `NoUniqueBeanDefinitionException` (message: *expected single matching bean but found 2*). This appears at startup wrapped inside an `UnsatisfiedDependencyException`.

**Solution 1: `@Primary`**

```java
package com.example.demo.notify;

import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {
    @Override
    public void send(String msg) { /* send email */ }
}
```

```java
package com.example.demo.notify;

import org.springframework.stereotype.Component;

@Component
public class SmsNotifier implements Notifier {
    @Override
    public void send(String msg) { /* send sms */ }
}
```

```java
package com.example.demo.notify;

import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(Notifier notifier) {   // receives EmailNotifier
        this.notifier = notifier;
    }
}
```

`@Primary` marks `EmailNotifier` as the default choice whenever more than one bean matches.

**Solution 2: `@Qualifier`** (here `@Primary` is removed from `EmailNotifier`)

```java
package com.example.demo.notify;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Explanation**

The default bean name is the class name with a lowercase first letter, so `SmsNotifier` becomes `smsNotifier`. `@Qualifier` selects the bean by name at the injection point. `@Primary` sets a global default, while `@Qualifier` chooses explicitly in one place. If both are present, `@Qualifier` wins.

---

### Q5. IoC: Bean Configuration

**Original code**

```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
@Service
public class ReportService {
    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | `ReportService` creates `AppConfig` with `new` instead of receiving the bean from the container | IoC violation |
| 2 | Every call to `run()` creates a new `HikariDataSource` (a new connection pool) | Runtime resource problem |
| 3 | `new HikariDataSource()` has no JDBC URL, user or password | Runtime (fails when a connection is requested) |
| 4 | Imports are missing | Compile-time |

**Why These Errors Occur**

Inversion of Control means that the container creates objects and manages their lifecycle, and the application code only declares what it needs. Here `ReportService` takes control back by calling `new AppConfig()`. That object is a plain Java object that was not created by Spring, so the call bypasses the container. It also bypasses the singleton scope. The container keeps one `dataSource` bean, but the manual call builds a separate pool each time. Those extra pools are never closed by Spring (it does not manage them), so connections leak. Also, a bare `HikariDataSource` has no configuration, so it cannot connect to any database.

**Corrected Code**

```java
package com.example.demo.config;

import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource(@Value("${spring.datasource.url}") String url,
                                 @Value("${spring.datasource.username}") String user,
                                 @Value("${spring.datasource.password}") String pass) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(url);
        ds.setUsername(user);
        ds.setPassword(pass);
        return ds;
    }
}
```

```java
package com.example.demo.service;

import java.sql.Connection;
import java.sql.SQLException;
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() throws SQLException {
        try (Connection conn = dataSource.getConnection()) {
            // use the connection to build the report
        }
    }
}
```

**Explanation**

`ReportService` now declares `DataSource` as a constructor dependency, and Spring injects the single shared bean defined in `AppConfig`. There is one connection pool for the whole application, and Spring closes it when the context shuts down. The connection details come from `application.properties`. *Note:* Spring Boot can also create a `HikariDataSource` automatically from the `spring.datasource.*` properties, so in a real project this `@Bean` method is often not needed at all. It is kept here because the question is about bean configuration.

---

### Q6. JPA: Entity Mapping

**Original code**

```java
@Entity
public class Student {
    private Long id;
    private String name;
    @Column(name = "email")
    private String email
    public Student() {}
}
```

**Problem Identification**

| # | Error | Type | Effect |
|---|---|---|---|
| 1 | Missing semicolon after `private String email` | Compile-time | Code does not compile |
| 2 | No field is annotated with `@Id` | Runtime | Hibernate fails at startup: *No identifier specified for entity* |
| 3 | Imports for `jakarta.persistence.Entity` and `Column` are missing | Compile-time | Annotations are not recognized |
| 4 | No `@GeneratedValue` on the id | Design/Runtime | The application must set the id manually, otherwise saving with a `null` id fails |
| 5 | No getters and setters | Design | Fields cannot be read or changed from other classes |

**Why These Errors Occur**

Every JPA entity must have a primary key because the persistence provider needs it to identify a row and to keep the entity in the persistence context. `@Entity` alone is not enough; the identifier must be marked with `@Id`. The semicolon is a normal Java syntax rule. Without `@GeneratedValue`, JPA assumes the application assigns the id itself.

**Corrected Code**

```java
package com.example.demo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

**Explanation**

`@Id` declares the primary key and `@GeneratedValue(strategy = GenerationType.IDENTITY)` lets the database auto-increment it. Because `@Id` is on a field, Hibernate uses field access. The public no-argument constructor is required by JPA and is already present. The `age` field used in Q7 is not added here because it is not part of the original question.

---

### Q7. JPA: Repository

**Original code**

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {
    List<Student> findByNameAndAge(String name);
}
```

**Problem Identification**

| # | Error | Type |
|---|---|---|
| 1 | `StudentRepository` is a `class`. A class cannot `extend` an interface | Compile-time |
| 2 | `JpaRepository<Student>` has one type argument, but it needs two: entity type and id type | Compile-time |
| 3 | `findByNameAndAge(String name)` has one parameter, but the method name contains two properties (`Name` and `Age`) | Runtime (startup failure) |
| 4 | `@Repository` is not needed on a Spring Data interface | Redundant |
| 5 | Imports for `JpaRepository` and `List` are missing | Compile-time |

**Why These Errors Occur**

`JpaRepository<T, ID>` is an interface, so a repository must also be an interface that extends it. Spring Data creates the implementation at runtime. The generic parameters tell Spring Data which entity it manages and what type its primary key is (`Student` and `Long`).

For derived queries, Spring Data parses the method name. `findByNameAndAge` becomes `WHERE name = ? AND age = ?`, so it needs two arguments in the same order as the properties. With only one, repository creation fails at startup with an exception such as `QueryCreationException`. The method also requires that `Student` has an `age` property. In Q6 the entity has none, so I assume `private int age;` (with getter and setter) is added to `Student`.

**Corrected Code**

```java
package com.example.demo.repository;

import com.example.demo.model.Student;
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

**Explanation**

The interface extends `JpaRepository<Student, Long>`, which gives ready-made methods such as `save`, `findById`, `findAll` and `deleteById`. Spring Boot detects the interface through auto-configuration and creates the proxy bean, so no `@Repository` is needed. The derived query now has one parameter for each property in its name.

---

### Q8. JDBC

**Original code**

```java
public List<String> getNames(String city) throws SQLException {
    Connection conn = DriverManager.getConnection(url, user, pass);
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(
        "SELECT name FROM users WHERE city = '" + city + "'");
    List<String> names = new ArrayList<>();
    while (rs.next()) {
        names.add(rs.getString("name"));
    }
    return names;
}
```

**Problem Identification**

| # | Problem | Category |
|---|---|---|
| 1 | The query is built by joining the user input `city` into the SQL string | Security: SQL injection |
| 2 | `Connection`, `Statement` and `ResultSet` are never closed | Resource leak |
| 3 | `url`, `user` and `pass` are not declared in the method | Assumption: they are fields of the class |

**Why These Errors Occur**

*SQL injection.* The input becomes part of the SQL command. If `city` is `' OR '1'='1`, the query turns into `WHERE city = '' OR '1'='1'` and returns every user. A malicious value can also read other tables or change data, depending on the database and driver. With `Statement`, the database cannot tell the difference between the query structure and the data.

*Resource leak.* Connections, statements and result sets hold database and memory resources. The method never closes them, and if an exception happens, closing would be skipped anyway. Many calls will exhaust the available connections, and the application will stop being able to talk to the database.

**Corrected Code**

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public class UserDao {

    private final String url;
    private final String user;
    private final String pass;

    public UserDao(String url, String user, String pass) {
        this.url = url;
        this.user = user;
        this.pass = pass;
    }

    public List<String> getNames(String city) throws SQLException {
        String sql = "SELECT name FROM users WHERE city = ?";
        List<String> names = new ArrayList<>();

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
}
```

**Alternative using Spring's `JdbcTemplate`**

```java
package com.example.demo.dao;

import java.util.List;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class UserJdbcDao {

    private final JdbcTemplate jdbcTemplate;

    public UserJdbcDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```

**Explanation**

The `?` placeholder keeps the SQL structure and the data separate. The driver sends `city` as a value, so `' OR '1'='1` is treated as a plain string to compare against. Resources declared in a try-with-resources block are closed automatically in reverse order, even when an exception is thrown. `JdbcTemplate` gives the same safety and handles the opening and closing of resources internally.

---

### Q9. REST API: Controller

**Original code**

```java
@Controller
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService userService;
    @GetMapping("/{id}")
    public User getUser(Long id) {
        return userService.findById(id);
    }
    @PostMapping
    public User create(User user) {
        return userService.save(user);
    }
}
```

**Problem Identification**

| # | Error | Effect |
|---|---|---|
| 1 | `@Controller` is used instead of `@RestController` | The returned `User` is treated as a view name instead of response data, so the request fails (usually an error page or a view resolution error) |
| 2 | `@PathVariable` is missing on `Long id` | `/api/users/5` is not bound to `id`. A simple type without annotation is treated as a request parameter, so `id` is looked for in `?id=5` and is `null` here |
| 3 | `@RequestBody` is missing on `User user` | The JSON body is not read. Spring tries to bind form or query parameters, so the `User` object has empty fields |
| 4 | Field injection with `@Autowired` | Works, but constructor injection is better (see Q3) |
| 5 | Imports are missing | Compile-time error |

**Why These Errors Occur**

`@Controller` is for MVC controllers that return view names. For REST APIs, `@RestController` is used, which is `@Controller` plus `@ResponseBody`, so the return value is written directly to the HTTP response (as JSON through Jackson). Method arguments are only bound to a specific part of the request when the annotation says so: `@PathVariable` for URI template values and `@RequestBody` for the request body.

**Corrected Code**

```java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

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

**Explanation**

`GET /api/users/5` now passes `5` into `id`, and the returned `User` is serialized to JSON. `POST /api/users` with a JSON body is deserialized into a `User` object. I assume `UserService` has `findById(Long)` and `save(User)` that return `User`. A more complete design would return `201 Created` for POST and handle the "not found" case, which is shown in Q10.

---

### Q10. REST API: HTTP Semantics and Error Handling

**Original code**

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    @Autowired
    private ProductRepository repo;
    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id).get();
    }
    @PostMapping("/delete/{id}")
    public String delete(@PathVariable Long id) {
        repo.deleteById(id);
        return "deleted";
    }
}
```

**Problem Identification**

| # | Problem | Why it is a problem |
|---|---|---|
| 1 | `findById(id).get()` is called without checking the `Optional` | If the product does not exist, `get()` throws `NoSuchElementException`, and the client receives `500 Internal Server Error` instead of `404 Not Found` |
| 2 | Deleting uses `POST` with a verb in the URI (`/delete/{id}`) | In REST, the HTTP method states the action and the URI names the resource. The correct form is `DELETE /api/products/{id}` |
| 3 | Delete always returns the text `"deleted"` with status 200 | The status code does not describe the result. A missing product should give `404`, and a successful delete should give `204 No Content` |
| 4 | Field injection and missing imports | Style and compile-time problems |

**Why These Errors Occur**

`findById` returns an `Optional<Product>` precisely because the row may not exist. Calling `get()` ignores that and turns a normal "not found" case into an unhandled exception. HTTP also defines `GET`, `POST`, `PUT` and `DELETE` for different operations, and clients and tools expect them to be used that way. Finally, status codes are part of the API contract, so `ResponseEntity` is used to control them. (In Spring Data JPA 3.x, `deleteById` does nothing when the id does not exist, so the controller must check by itself with `existsById` to be able to return 404.)

**Corrected Code**

```java
package com.example.demo.controller;

import com.example.demo.model.Product;
import com.example.demo.repository.ProductRepository;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)                    // 200 OK with the product
                   .orElse(ResponseEntity.notFound().build()); // 404 Not Found
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();          // 404 Not Found
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();             // 204 No Content
    }
}
```

**Explanation**

| Request | Result | Status |
|---|---|---|
| `GET /api/products/3` (exists) | Product as JSON | 200 OK |
| `GET /api/products/99` (missing) | Empty body | 404 Not Found |
| `DELETE /api/products/3` (exists) | Product removed, empty body | 204 No Content |
| `DELETE /api/products/99` (missing) | Empty body | 404 Not Found |

`Optional.map(...).orElse(...)` handles both cases without calling `get()`. I assume `ProductRepository` extends `JpaRepository<Product, Long>`.

---

## Conclusion

This assignment showed that most Spring Boot errors come from a few core ideas. The container can only manage objects that it knows about (stereotypes and `@Bean`), and it injects dependencies after construction. When the types are ambiguous, the developer must guide the container. Entities need an identifier, repositories are interfaces with correct generics, and JDBC code must use parameters and close its resources. Finally, REST controllers must use the right annotations, HTTP methods and status codes so the API behaves in a predictable way. Solving these ten questions helped me connect the theory from the Spring Basic tutorial with real error messages and fixes.

## References

1. Spring Boot Reference Documentation, official documentation: <https://docs.spring.io/spring-boot/index.html>
2. Spring Framework Reference Documentation, official documentation: <https://docs.spring.io/spring-framework/reference/>
3. Spring Data JPA Reference Documentation, official documentation: <https://docs.spring.io/spring-data/jpa/reference/>
4. Jakarta Persistence specification, Jakarta EE: <https://jakarta.ee/specifications/persistence/>
5. Oracle, *JDBC Basics* (The Java Tutorials): <https://docs.oracle.com/javase/tutorial/jdbc/basics/>
6. Course material: Spring Basic Tutorial provided in the course (ICT 3107 and ICT 3108)
