# Phase 2 — Spring Boot Basics

> **Goal:** Generate your first Spring Boot project, understand the core concepts of the Spring Framework (IoC, DI, Beans), and run a working web application on your machine.

---

## 📋 Table of Contents

1. [What Is Spring Boot?](#1-what-is-spring-boot)
2. [Generating Your First Project](#2-generating-your-first-project)
3. [Project Structure Explained](#3-project-structure-explained)
4. [How Spring Boot Starts](#4-how-spring-boot-starts)
5. [Inversion of Control & Dependency Injection](#5-inversion-of-control--dependency-injection)
6. [Spring Beans and Component Stereotypes](#6-spring-beans-and-component-stereotypes)
7. [application.properties](#7-applicationproperties)
8. [Profiles — dev vs prod](#8-profiles--dev-vs-prod)
9. [Logging](#9-logging)
10. [Your Hello Spring Project](#10-your-hello-spring-project)
11. [Knowledge Check](#11-knowledge-check)

---

## 1. What Is Spring Boot?

**Spring Framework** is a massive Java framework that provides tools for dependency injection, web MVC, data access, security, and much more. It exists since 2003 and powers a huge proportion of enterprise Java applications worldwide.

**Spring Boot** is an opinionated layer on top of Spring Framework that eliminates most configuration boilerplate. Instead of writing hundreds of lines of XML config, Spring Boot uses _auto-configuration_ — it looks at your classpath, sees what libraries you have, and configures them sensibly by default.

### The key ideas:

| Concept              | What it means                                                                           |
| -------------------- | --------------------------------------------------------------------------------------- |
| Auto-configuration   | Spring Boot configures libraries automatically based on what is on your classpath       |
| Embedded server      | A Tomcat server is bundled inside your JAR — no separate server installation needed     |
| Starter dependencies | Pre-packaged sets of dependencies for common use cases (e.g. `spring-boot-starter-web`) |
| Production ready     | Built-in health checks, metrics, and monitoring via Spring Actuator                     |

### Spring vs Spring Boot

```
Spring Framework:
  You configure everything manually (DataSource, DispatcherServlet, ViewResolver, etc.)

Spring Boot:
  You add spring-boot-starter-web → Tomcat, Spring MVC, Jackson all configured automatically
  You add spring-boot-starter-data-jpa → Hibernate, DataSource, TransactionManager all configured automatically
```

---

## 2. Generating Your First Project

Go to [start.spring.io](https://start.spring.io) — the official Spring Initializr.

Configure it as follows:

| Field       | Value                 |
| ----------- | --------------------- |
| Project     | Maven                 |
| Language    | Java                  |
| Spring Boot | 3.x.x (latest stable) |
| Group       | `com.yourname`        |
| Artifact    | `hello-spring`        |
| Packaging   | Jar                   |
| Java        | 17                    |

Click **Add Dependencies** and add:

- **Spring Web** — adds Spring MVC and embedded Tomcat

Click **Generate** → download and unzip the file → open in IntelliJ IDEA.

IntelliJ will automatically import Maven dependencies. Wait for the sync to complete (watch the progress bar at the bottom).

---

## 3. Project Structure Explained

```
hello-spring/
├── pom.xml                                   ← Maven config and dependencies
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/yourname/hellospring/
    │   │       └── HelloSpringApplication.java  ← Entry point
    │   └── resources/
    │       ├── application.properties           ← App configuration
    │       ├── static/                          ← Static files (CSS, JS, images)
    │       └── templates/                       ← Server-side templates (Thymeleaf)
    └── test/
        └── java/
            └── com/yourname/hellospring/
                └── HelloSpringApplicationTests.java  ← Test class
```

### The `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <!-- Spring Boot parent — provides default versions for hundreds of libraries -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <groupId>com.yourname</groupId>
    <artifactId>hello-spring</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>hello-spring</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Brings in Spring MVC + embedded Tomcat + Jackson (JSON) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Testing support -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- Packages your app as an executable JAR -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 4. How Spring Boot Starts

The entry point of every Spring Boot application:

```java
package com.yourname.hellospring;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication   // ← this is the magic annotation
public class HelloSpringApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloSpringApplication.class, args);
    }
}
```

### What `@SpringBootApplication` does

It is a shortcut for three annotations combined:

```
@SpringBootApplication
  = @Configuration        ← This class is a source of Spring Bean definitions
  + @EnableAutoConfiguration ← Trigger Spring Boot's auto-configuration mechanism
  + @ComponentScan        ← Scan this package and sub-packages for Spring components
```

### The startup sequence

```
1. main() is called
2. SpringApplication.run() is called
3. Spring creates the ApplicationContext (the container for all your objects)
4. @ComponentScan finds all @Component, @Service, @Repository, @Controller classes
5. Spring instantiates them, wires dependencies, calls @PostConstruct methods
6. Auto-configuration kicks in (Tomcat starts, Jackson configured, etc.)
7. App listens on port 8080
```

### Run the application

In IntelliJ: click the green ▶ button next to the `main` method.

Or from the terminal:

```bash
cd hello-spring
mvn spring-boot:run
```

You should see in the console:

```
Tomcat started on port(s): 8080 (http)
Started HelloSpringApplication in 1.234 seconds
```

Open your browser: [http://localhost:8080](http://localhost:8080)

You will see a Whitelabel Error Page — that is correct! It means Spring Boot started successfully, but you have not defined any endpoints yet.

---

## 5. Inversion of Control & Dependency Injection

This is the most important concept in Spring. Once you understand it, everything else makes sense.

### The Problem (without Spring)

```java
// Without dependency injection — tightly coupled
public class OrderService {

    // OrderService creates its own dependency — bad!
    private EmailService emailService = new EmailService();
    private PaymentService paymentService = new PaymentService();

    public void placeOrder(Order order) {
        paymentService.charge(order);
        emailService.sendConfirmation(order);
    }
}

// Problems:
// 1. You cannot swap EmailService for a different implementation without changing OrderService
// 2. You cannot test OrderService without real EmailService and PaymentService
// 3. Classes are tightly coupled — changes ripple everywhere
```

### The Solution (with Spring DI)

```java
// With dependency injection — loosely coupled
@Service
public class OrderService {

    // Spring injects these — OrderService does not create them
    private final EmailService emailService;
    private final PaymentService paymentService;

    // Constructor injection — the preferred style
    public OrderService(EmailService emailService, PaymentService paymentService) {
        this.emailService = emailService;
        this.paymentService = paymentService;
    }

    public void placeOrder(Order order) {
        paymentService.charge(order);
        emailService.sendConfirmation(order);
    }
}
```

**Inversion of Control (IoC):** Instead of your code controlling when objects are created, Spring controls it. You declare what you need; Spring provides it.

**Dependency Injection (DI):** Spring _injects_ (passes in) the dependencies your class needs, typically through the constructor.

### Types of Injection

```java
// 1. Constructor injection (RECOMMENDED — makes dependencies explicit and testable)
@Service
public class ProductService {
    private final ProductRepository repo;

    public ProductService(ProductRepository repo) {  // Spring injects repo here
        this.repo = repo;
    }
}

// 2. Field injection (NOT recommended — hides dependencies, hard to test)
@Service
public class ProductService {
    @Autowired
    private ProductRepository repo;  // Spring injects directly into the field
}

// 3. Setter injection (occasional use cases only)
@Service
public class ProductService {
    private ProductRepository repo;

    @Autowired
    public void setRepo(ProductRepository repo) {
        this.repo = repo;
    }
}
```

> **Rule of thumb:** Always use constructor injection. When you see `@Autowired` on a field in old code, that is a code smell.

---

## 6. Spring Beans and Component Stereotypes

A **Bean** is any object managed by Spring's IoC container. Spring creates it, wires its dependencies, and destroys it when the application shuts down.

### Stereotype Annotations

Spring provides four main annotations to declare a class as a Bean:

```java
// @Component — generic Spring-managed component
// Use when no more specific stereotype fits
@Component
public class PasswordEncoder {
    public String encode(String raw) {
        return BCrypt.hash(raw);
    }
}

// @Service — marks business logic classes
// Functionally identical to @Component, but conveys intent
@Service
public class UserService {
    public User registerUser(String email, String password) { ... }
}

// @Repository — marks data access classes
// Additionally translates database exceptions into Spring's DataAccessException
@Repository
public class UserRepository {
    public Optional<User> findByEmail(String email) { ... }
}

// @Controller / @RestController — marks web layer classes (covered in Phase 3)
@RestController
public class UserController { ... }
```

### Layer architecture in Spring Boot

```
Browser / API Client
        ↓
  @RestController    ← handles HTTP request/response
        ↓
    @Service         ← business logic
        ↓
  @Repository        ← data access (database)
        ↓
    Database
```

Each layer only knows about the layer directly below it. Your Controller calls your Service. Your Service calls your Repository. Your Repository talks to the database. This separation makes the code testable and maintainable.

### @Bean — manual registration

For third-party classes you cannot annotate:

```java
@Configuration   // marks this class as a source of Bean definitions
public class AppConfig {

    @Bean   // tells Spring: manage the object returned by this method
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, false);
        return mapper;
    }
}
```

---

## 7. application.properties

`src/main/resources/application.properties` is where you configure your application. Spring Boot reads it at startup.

```properties
# Server configuration
server.port=8080
server.servlet.context-path=/api

# Application name (used in logs and Spring Cloud)
spring.application.name=hello-spring

# Database (we'll use this in Phase 4)
spring.datasource.url=jdbc:postgresql://localhost:5432/bookstore
spring.datasource.username=postgres
spring.datasource.password=secret

# JPA/Hibernate (Phase 4)
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Logging level
logging.level.root=INFO
logging.level.com.yourname=DEBUG

# Custom properties (you can define anything)
app.name=My Bookstore API
app.version=1.0.0
```

### Reading custom properties

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component
public class AppInfo {

    @Value("${app.name}")
    private String appName;

    @Value("${app.version}")
    private String version;

    public void printInfo() {
        System.out.println(appName + " v" + version);
    }
}
```

### @ConfigurationProperties (for grouped config)

```java
// In application.properties:
// app.name=My Bookstore API
// app.version=1.0.0
// app.max-results=50

@Component
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    private String version;
    private int maxResults;

    // Getters and setters required
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    // ... etc
}
```

---

## 8. Profiles — dev vs prod

Profiles let you have different configurations for different environments without changing code.

```
src/main/resources/
├── application.properties           ← shared config
├── application-dev.properties       ← dev-only config (H2 database, debug logging)
└── application-prod.properties      ← prod-only config (real DB, info logging)
```

```properties
# application-dev.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.jpa.show-sql=true
logging.level.com.yourname=DEBUG

# application-prod.properties
spring.datasource.url=jdbc:postgresql://prod-host:5432/bookstore
spring.jpa.show-sql=false
logging.level.root=WARN
```

Activate a profile:

```properties
# In application.properties
spring.profiles.active=dev
```

Or via command line (for production):

```bash
java -jar app.jar --spring.profiles.active=prod
```

---

## 9. Logging

Spring Boot uses SLF4J (a logging facade) backed by Logback by default. Never use `System.out.println()` in production code — use a logger.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    // Create a logger for this class
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public void processOrder(Long orderId) {
        log.debug("Processing order {}", orderId);

        try {
            // ... business logic
            log.info("Order {} processed successfully", orderId);
        } catch (Exception e) {
            log.error("Failed to process order {}: {}", orderId, e.getMessage(), e);
        }
    }
}
```

Log levels (from least to most severe):

```
TRACE → DEBUG → INFO → WARN → ERROR
```

In development, use `DEBUG`. In production, use `INFO` or `WARN`.

---

## 10. Your Hello Spring Project

Now let us build something. Create these files in your `hello-spring` project.

### Step 1 — A simple service

```java
// src/main/java/com/yourname/hellospring/service/GreetingService.java
package com.yourname.hellospring.service;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class GreetingService {

    @Value("${app.greeting.message:Hello}")  // default value after colon
    private String defaultGreeting;

    public String greet(String name) {
        return defaultGreeting + ", " + name + "! Welcome to Spring Boot.";
    }

    public String greetAll(java.util.List<String> names) {
        return names.stream()
            .map(this::greet)
            .collect(java.util.stream.Collectors.joining(" | "));
    }
}
```

### Step 2 — A controller to expose it

```java
// src/main/java/com/yourname/hellospring/controller/GreetingController.java
package com.yourname.hellospring.controller;

import com.yourname.hellospring.service.GreetingService;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/greet")
public class GreetingController {

    private final GreetingService greetingService;

    // Constructor injection
    public GreetingController(GreetingService greetingService) {
        this.greetingService = greetingService;
    }

    // GET /greet?name=Alice
    @GetMapping
    public Map<String, String> greet(@RequestParam(defaultValue = "World") String name) {
        return Map.of("message", greetingService.greet(name));
    }

    // GET /greet/Alice
    @GetMapping("/{name}")
    public Map<String, String> greetByPath(@PathVariable String name) {
        return Map.of("message", greetingService.greet(name));
    }
}
```

### Step 3 — Add custom property

```properties
# application.properties
server.port=8080
spring.application.name=hello-spring
app.greeting.message=Greetings
```

### Step 4 — Run and test

```bash
mvn spring-boot:run
```

Test in your browser or Postman:

```
GET http://localhost:8080/greet?name=Alice
→ {"message": "Greetings, Alice! Welcome to Spring Boot."}

GET http://localhost:8080/greet/Bob
→ {"message": "Greetings, Bob! Welcome to Spring Boot."}
```

### Step 5 — Push to GitHub

```bash
cd hello-spring
git init
echo "target/" > .gitignore
echo ".idea/" >> .gitignore
git add .
git commit -m "feat: initial hello-spring application"
git remote add origin https://github.com/yourname/spring-boot-zero-to-hero.git
git push -u origin main
```

---

## 11. Knowledge Check

- [ ] I can generate a Spring Boot project from start.spring.io
- [ ] I understand what `@SpringBootApplication` does under the hood
- [ ] I know the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`
- [ ] I prefer constructor injection over field injection and can explain why
- [ ] I understand what a Spring Bean is and what the IoC container does
- [ ] I can read a custom property from `application.properties` using `@Value`
- [ ] I know what Spring Profiles are and how to activate them
- [ ] I use `Logger` instead of `System.out.println()` in my code

---

## ✅ Phase 2 Complete

You now understand the core of Spring Boot. In Phase 3, you will build a real REST API — with multiple endpoints, proper request/response models, and full CRUD operations.

**[→ Continue to Phase 3: Building REST APIs](../phase-3-rest-api/README.md)**

---

_Phase 2 of 6 — Spring Boot Zero to Hero_
