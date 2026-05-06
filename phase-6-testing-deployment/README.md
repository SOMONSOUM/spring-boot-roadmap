# Phase 6 — Testing & Deployment

> **Goal:** Write unit tests, integration tests, and slice tests to verify your API works correctly. Then containerize the application with Docker and deploy it to the cloud with a CI/CD pipeline using GitHub Actions.

---

## 📋 Table of Contents

1. [The Testing Pyramid](#1-the-testing-pyramid)
2. [Testing Dependencies](#2-testing-dependencies)
3. [Unit Tests with JUnit 5 & Mockito](#3-unit-tests-with-junit-5--mockito)
4. [Repository Tests with @DataJpaTest](#4-repository-tests-with-datajpatest)
5. [Controller Tests with @WebMvcTest](#5-controller-tests-with-webmvctest)
6. [Integration Tests with @SpringBootTest](#6-integration-tests-with-springboottest)
7. [Testing Security](#7-testing-security)
8. [Test Data Builders](#8-test-data-builders)
9. [Dockerizing Your Application](#9-dockerizing-your-application)
10. [Docker Compose for Local Dev](#10-docker-compose-for-local-dev)
11. [Deploying to Railway](#11-deploying-to-railway)
12. [CI/CD with GitHub Actions](#12-cicd-with-github-actions)
13. [Spring Boot Actuator — Health & Monitoring](#13-spring-boot-actuator--health--monitoring)
14. [Final Project Structure](#14-final-project-structure)
15. [Knowledge Check & Graduation](#15-knowledge-check--graduation)

---

## 1. The Testing Pyramid

Write more of the cheaper, faster tests. Write fewer of the expensive, slower tests.

```
        ╱‾‾‾‾‾‾‾╲
       ╱  E2E Tests  ╲       ← Few. Full system. Slow. (Postman/Newman, Selenium)
      ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
     ╱  Integration Tests  ╲  ← Some. Real Spring context. Medium speed. (@SpringBootTest)
    ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
   ╱      Unit Tests         ╲ ← Many. Isolated. Fast. (JUnit + Mockito)
  ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
```

**Unit tests:** Test a single class or method in isolation. All dependencies are mocked. Runs in milliseconds.

**Integration tests:** Test how layers work together. Spring context is loaded. A real (or in-memory) database is used.

**E2E tests:** Test the full system from HTTP request to database and back. Slowest, fewest.

For a Spring Boot API, the sweet spot is:

- Many unit tests for service business logic
- Slice tests (`@WebMvcTest`, `@DataJpaTest`) for the controller and repository layers
- A handful of `@SpringBootTest` integration tests for critical flows (login, create book, etc.)

---

## 2. Testing Dependencies

These are already included via `spring-boot-starter-test`. Verify in `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- For testing secured endpoints -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

`spring-boot-starter-test` includes:

- **JUnit 5** — test framework
- **Mockito** — mocking library
- **AssertJ** — fluent assertion library (better than JUnit's built-in assertions)
- **MockMvc** — test HTTP layer without starting a real server
- **TestRestTemplate** — for full integration tests with a running server

---

## 3. Unit Tests with JUnit 5 & Mockito

Unit tests are the backbone of your test suite. Test your service logic with all dependencies mocked.

```java
// src/test/java/com/yourname/bookstore/service/BookServiceTest.java
package com.yourname.bookstore.service;

import com.yourname.bookstore.dto.BookRequest;
import com.yourname.bookstore.dto.BookResponse;
import com.yourname.bookstore.exception.BookNotFoundException;
import com.yourname.bookstore.model.Book;
import com.yourname.bookstore.repository.BookRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.*;

@ExtendWith(MockitoExtension.class)  // enables Mockito annotations
class BookServiceTest {

    @Mock
    private BookRepository bookRepository;  // Mockito creates a fake implementation

    @InjectMocks
    private BookService bookService;  // injects the mock above into this real instance

    private Book sampleBook;
    private BookRequest sampleRequest;

    @BeforeEach
    void setUp() {
        sampleBook = Book.builder()
                .id(1L)
                .title("Clean Code")
                .author("Robert C. Martin")
                .isbn("978-0132350884")
                .price(35.99)
                .genre("Technology")
                .available(true)
                .build();

        sampleRequest = new BookRequest();
        sampleRequest.setTitle("Clean Code");
        sampleRequest.setAuthor("Robert C. Martin");
        sampleRequest.setIsbn("978-0132350884");
        sampleRequest.setPrice(35.99);
        sampleRequest.setGenre("Technology");
    }

    @Nested
    @DisplayName("getBookById()")
    class GetBookById {

        @Test
        @DisplayName("should return book when it exists")
        void shouldReturnBook_whenBookExists() {
            // given
            given(bookRepository.findById(1L)).willReturn(Optional.of(sampleBook));

            // when
            BookResponse result = bookService.getBookById(1L);

            // then
            assertThat(result).isNotNull();
            assertThat(result.getId()).isEqualTo(1L);
            assertThat(result.getTitle()).isEqualTo("Clean Code");
            assertThat(result.getAuthor()).isEqualTo("Robert C. Martin");
        }

        @Test
        @DisplayName("should throw BookNotFoundException when book does not exist")
        void shouldThrowException_whenBookNotFound() {
            // given
            given(bookRepository.findById(99L)).willReturn(Optional.empty());

            // when / then
            assertThatThrownBy(() -> bookService.getBookById(99L))
                    .isInstanceOf(BookNotFoundException.class)
                    .hasMessageContaining("99");
        }
    }

    @Nested
    @DisplayName("createBook()")
    class CreateBook {

        @Test
        @DisplayName("should save and return book when ISBN is unique")
        void shouldCreateBook_whenIsbnIsUnique() {
            // given
            given(bookRepository.existsByIsbn("978-0132350884")).willReturn(false);
            given(bookRepository.save(any(Book.class))).willReturn(sampleBook);

            // when
            BookResponse result = bookService.createBook(sampleRequest);

            // then
            assertThat(result.getTitle()).isEqualTo("Clean Code");
            then(bookRepository).should().save(any(Book.class));
        }

        @Test
        @DisplayName("should throw exception when ISBN already exists")
        void shouldThrowException_whenIsbnExists() {
            // given
            given(bookRepository.existsByIsbn("978-0132350884")).willReturn(true);

            // when / then
            assertThatThrownBy(() -> bookService.createBook(sampleRequest))
                    .isInstanceOf(DuplicateIsbnException.class);

            then(bookRepository).should(never()).save(any());
        }
    }

    @Nested
    @DisplayName("getAllBooks()")
    class GetAllBooks {

        @Test
        @DisplayName("should return all books as responses")
        void shouldReturnAllBooks() {
            // given
            given(bookRepository.findAll()).willReturn(List.of(sampleBook));

            // when
            List<BookResponse> result = bookService.getAllBooks();

            // then
            assertThat(result).hasSize(1);
            assertThat(result.get(0).getTitle()).isEqualTo("Clean Code");
        }

        @Test
        @DisplayName("should return empty list when no books exist")
        void shouldReturnEmptyList_whenNoBooksExist() {
            given(bookRepository.findAll()).willReturn(List.of());
            assertThat(bookService.getAllBooks()).isEmpty();
        }
    }

    @Test
    @DisplayName("deleteBook() should delete when book exists")
    void shouldDeleteBook_whenBookExists() {
        given(bookRepository.existsById(1L)).willReturn(true);
        bookService.deleteBook(1L);
        then(bookRepository).should().deleteById(1L);
    }
}
```

### Mockito Quick Reference

```java
// Stubbing — define what a mock returns
given(repo.findById(1L)).willReturn(Optional.of(book));     // BDD style
when(repo.findById(1L)).thenReturn(Optional.of(book));       // classic style
given(repo.findById(99L)).willThrow(new RuntimeException()); // throw exception

// Verification — confirm a method was called
then(repo).should().save(any(Book.class));         // was called once
then(repo).should(times(2)).findAll();             // called exactly twice
then(repo).should(never()).deleteById(any());      // never called

// Argument matchers
any()                  // any argument
any(Book.class)        // any Book instance
eq("specific value")   // exact match
argThat(b -> b.getPrice() > 0)  // custom matcher
```

---

## 4. Repository Tests with @DataJpaTest

`@DataJpaTest` loads only the JPA-related layer (no web layer, no security). It uses an embedded H2 database by default.

```java
// src/test/java/com/yourname/bookstore/repository/BookRepositoryTest.java
package com.yourname.bookstore.repository;

import com.yourname.bookstore.model.Book;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
class BookRepositoryTest {

    @Autowired
    private BookRepository bookRepository;

    private Book savedBook;

    @BeforeEach
    void setUp() {
        savedBook = bookRepository.save(Book.builder()
                .title("Refactoring")
                .author("Martin Fowler")
                .isbn("978-0201485677")
                .price(45.00)
                .genre("Technology")
                .available(true)
                .build());
    }

    @Test
    void shouldFindByIsbn() {
        Optional<Book> result = bookRepository.findByIsbn("978-0201485677");
        assertThat(result).isPresent();
        assertThat(result.get().getTitle()).isEqualTo("Refactoring");
    }

    @Test
    void shouldReturnEmptyOptional_whenIsbnNotFound() {
        Optional<Book> result = bookRepository.findByIsbn("000-0000000000");
        assertThat(result).isEmpty();
    }

    @Test
    void existsByIsbn_shouldReturnTrue_whenIsbnExists() {
        assertThat(bookRepository.existsByIsbn("978-0201485677")).isTrue();
    }

    @Test
    void findByGenre_shouldReturnMatchingBooks() {
        bookRepository.save(Book.builder().title("Other Book").author("Author").isbn("111").price(10).genre("Fiction").available(true).build());

        var techBooks = bookRepository.findByGenre("Technology");
        assertThat(techBooks).hasSize(1);
        assertThat(techBooks.get(0).getTitle()).isEqualTo("Refactoring");
    }

    @Test
    void searchBooks_shouldSupportPagination() {
        for (int i = 0; i < 5; i++) {
            bookRepository.save(Book.builder()
                    .title("Book " + i).author("Author").isbn("isbn-" + i)
                    .price(10 + i).genre("Technology").available(true).build());
        }

        Page<Book> page = bookRepository.searchBooks("Technology", null, PageRequest.of(0, 3));
        assertThat(page.getContent()).hasSize(3);
        assertThat(page.getTotalElements()).isEqualTo(6); // 1 from @BeforeEach + 5 above
    }
}
```

---

## 5. Controller Tests with @WebMvcTest

`@WebMvcTest` loads only the web layer. All services must be mocked.

```java
// src/test/java/com/yourname/bookstore/controller/BookControllerTest.java
package com.yourname.bookstore.controller;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.yourname.bookstore.dto.BookResponse;
import com.yourname.bookstore.exception.BookNotFoundException;
import com.yourname.bookstore.service.BookService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;

import static org.mockito.BDDMockito.given;
import static org.mockito.ArgumentMatchers.any;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(BookController.class)
class BookControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockBean
    private BookService bookService;

    @Test
    @WithMockUser   // simulates an authenticated user
    void getAllBooks_shouldReturn200_withBookList() throws Exception {
        given(bookService.getAllBooks()).willReturn(List.of(
            BookResponse.builder().id(1L).title("Clean Code").author("Martin").price(35.99).build()
        ));

        mockMvc.perform(get("/api/v1/books"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.success").value(true))
                .andExpect(jsonPath("$.data[0].title").value("Clean Code"))
                .andExpect(jsonPath("$.data[0].price").value(35.99));
    }

    @Test
    @WithMockUser
    void getBookById_shouldReturn404_whenBookNotFound() throws Exception {
        given(bookService.getBookById(99L)).willThrow(new BookNotFoundException(99L));

        mockMvc.perform(get("/api/v1/books/99"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.success").value(false))
                .andExpect(jsonPath("$.message").value("Book with id 99 was not found"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void createBook_shouldReturn201_whenValidRequest() throws Exception {
        String requestJson = """
            {
              "title": "Clean Code",
              "author": "Robert C. Martin",
              "isbn": "9780132350884",
              "price": 35.99,
              "genre": "Technology"
            }
            """;

        given(bookService.createBook(any())).willReturn(
            BookResponse.builder().id(1L).title("Clean Code").build()
        );

        mockMvc.perform(post("/api/v1/books")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(requestJson)
                        .with(csrf()))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.data.id").value(1));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void createBook_shouldReturn400_whenTitleIsBlank() throws Exception {
        String requestJson = """
            {
              "title": "",
              "price": 35.99
            }
            """;

        mockMvc.perform(post("/api/v1/books")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(requestJson)
                        .with(csrf()))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.data.title").value("Title is required"));
    }
}
```

---

## 6. Integration Tests with @SpringBootTest

Integration tests load the full Spring application context and test all layers together.

```java
// src/test/java/com/yourname/bookstore/integration/BookIntegrationTest.java
package com.yourname.bookstore.integration;

import com.yourname.bookstore.dto.AuthResponse;
import com.yourname.bookstore.dto.LoginRequest;
import com.yourname.bookstore.dto.RegisterRequest;
import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;
import org.springframework.test.context.ActiveProfiles;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")   // uses application-test.properties (H2 database)
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class BookIntegrationTest {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    private String adminToken;

    private String baseUrl() {
        return "http://localhost:" + port + "/api/v1";
    }

    @Test
    @Order(1)
    @DisplayName("Admin can register")
    void adminCanRegister() {
        RegisterRequest request = new RegisterRequest();
        request.setEmail("admin@test.com");
        request.setPassword("Admin@1234");
        request.setFirstName("Admin");
        request.setLastName("User");

        ResponseEntity<String> response = restTemplate.postForEntity(
            baseUrl() + "/auth/register", request, String.class
        );
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
    }

    @Test
    @Order(2)
    @DisplayName("Admin can login and receive JWT")
    void adminCanLogin() {
        LoginRequest request = new LoginRequest("admin@test.com", "Admin@1234");
        ResponseEntity<AuthResponse> response = restTemplate.postForEntity(
            baseUrl() + "/auth/login", request, AuthResponse.class
        );
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getToken()).isNotBlank();
        adminToken = response.getBody().getToken();
    }

    @Test
    @Order(3)
    @DisplayName("Unauthenticated user can GET books")
    void unauthenticatedCanGetBooks() {
        ResponseEntity<String> response = restTemplate.getForEntity(
            baseUrl() + "/books", String.class
        );
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
    }

    @Test
    @Order(4)
    @DisplayName("Unauthenticated user cannot POST books")
    void unauthenticatedCannotCreateBook() {
        ResponseEntity<String> response = restTemplate.postForEntity(
            baseUrl() + "/books", """
                {"title":"Test","author":"A","price":10.0}
            """, String.class
        );
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
}
```

---

## 7. Testing Security

```java
// Simulate different user roles in tests
@Test
@WithMockUser(username = "user@test.com", roles = "USER")
void userCanReadBooks() { ... }

@Test
@WithMockUser(roles = "ADMIN")
void adminCanDeleteBook() { ... }

@Test
void anonymousCannotAccessProtectedEndpoint() throws Exception {
    mockMvc.perform(get("/api/v1/admin/dashboard"))
            .andExpect(status().isUnauthorized());
}
```

---

## 8. Test Data Builders

Use builder classes to create consistent test data without repetition.

```java
// src/test/java/com/yourname/bookstore/util/BookTestDataBuilder.java
public class BookTestDataBuilder {

    public static Book aBook() {
        return Book.builder()
                .id(1L)
                .title("Clean Code")
                .author("Robert C. Martin")
                .isbn("978-0132350884")
                .price(35.99)
                .genre("Technology")
                .available(true)
                .build();
    }

    public static Book aBook(Consumer<Book.BookBuilder> customizer) {
        Book.BookBuilder builder = Book.builder()
                .id(1L).title("Default Title").author("Default Author")
                .isbn("000-0000000000").price(10.0).genre("Fiction").available(true);
        customizer.accept(builder);
        return builder.build();
    }
}

// Usage in tests
Book expensiveBook = BookTestDataBuilder.aBook(b -> b.price(199.99).genre("Premium"));
```

---

## 9. Dockerizing Your Application

### Dockerfile

```dockerfile
# Multi-stage build — stage 1: build the JAR
FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /app

# Copy Maven wrapper and pom.xml first (Docker layer caching)
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

# Copy source and build
COPY src ./src
RUN ./mvnw clean package -DskipTests

# Stage 2: run only the JAR — much smaller final image
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Create non-root user for security
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Build and run Docker image

```bash
# Build the image
docker build -t bookstore-api:latest .

# Run locally
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/bookstore \
  -e SPRING_DATASOURCE_USERNAME=bookstore_user \
  -e SPRING_DATASOURCE_PASSWORD=bookstore_pass \
  -e JWT_SECRET=your-secret-key \
  bookstore-api:latest
```

### .dockerignore

```
target/
.git/
.idea/
*.iml
*.log
.DS_Store
```

---

## 10. Docker Compose for Local Dev

```yaml
# docker-compose.yml
version: "3.8"

services:
  db:
    image: postgres:15-alpine
    container_name: bookstore-db
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore_user
      POSTGRES_PASSWORD: bookstore_pass
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookstore_user -d bookstore"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build: .
    container_name: bookstore-api
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookstore
      SPRING_DATASOURCE_USERNAME: bookstore_user
      SPRING_DATASOURCE_PASSWORD: bookstore_pass
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy

volumes:
  postgres-data:
```

```bash
# Start everything
docker compose up -d

# View logs
docker compose logs -f api

# Stop everything
docker compose down

# Stop and remove volumes (wipes database)
docker compose down -v
```

---

## 11. Deploying to Railway

[Railway](https://railway.app) is the easiest cloud platform for deploying Spring Boot apps with a database.

1. Push your code to GitHub
2. Sign up at [railway.app](https://railway.app) with your GitHub account
3. **New Project** → **Deploy from GitHub repo** → select your repo
4. Railway auto-detects it is a Java/Maven project
5. Add a **PostgreSQL** service: click **+ New** → **Database** → **PostgreSQL**
6. Set environment variables in Railway dashboard:

```
SPRING_PROFILES_ACTIVE=prod
JWT_SECRET=<generate a long random string>
SPRING_DATASOURCE_URL=${RAILWAY_DATABASE_URL}  (Railway provides this automatically)
```

7. Click **Deploy** — Railway builds and deploys automatically
8. Get your public URL from the **Settings** tab

### Deploying to Render (alternative)

1. Create a [Render](https://render.com) account
2. New → **Web Service** → connect your GitHub repo
3. Build command: `mvn clean package -DskipTests`
4. Start command: `java -jar target/*.jar`
5. Add a **PostgreSQL** database from the Render dashboard
6. Set environment variables as above
7. Click **Create Web Service**

---

## 12. CI/CD with GitHub Actions

Create `.github/workflows/ci.yml` in your repository:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: bookstore_test
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_pass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"
          cache: maven

      - name: Run tests
        run: mvn clean test
        env:
          SPRING_PROFILES_ACTIVE: test
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/bookstore_test
          SPRING_DATASOURCE_USERNAME: test_user
          SPRING_DATASOURCE_PASSWORD: test_pass
          JWT_SECRET: test-secret-key-minimum-32-characters-long

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: target/surefire-reports/

  build:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"
          cache: maven

      - name: Build JAR
        run: mvn clean package -DskipTests

      - name: Build Docker image
        run: docker build -t bookstore-api:${{ github.sha }} .

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Push to Docker Hub
        run: |
          docker tag bookstore-api:${{ github.sha }} ${{ secrets.DOCKER_USERNAME }}/bookstore-api:latest
          docker push ${{ secrets.DOCKER_USERNAME }}/bookstore-api:latest
```

### Set up GitHub Secrets

In your GitHub repo → Settings → Secrets and variables → Actions:

- `DOCKER_USERNAME` — your Docker Hub username
- `DOCKER_TOKEN` — your Docker Hub access token

---

## 13. Spring Boot Actuator — Health & Monitoring

Actuator exposes production-ready endpoints for monitoring.

```xml
<!-- Add to pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```properties
# application.properties
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=when-authorized
management.info.env.enabled=true

info.app.name=Bookstore API
info.app.version=1.0.0
info.app.description=A Spring Boot REST API for managing books
```

Available endpoints:

```
GET /actuator/health    → {"status": "UP", "components": {...}}
GET /actuator/info      → {"app": {"name": "Bookstore API", "version": "1.0.0"}}
GET /actuator/metrics   → list of available metrics
GET /actuator/metrics/jvm.memory.used → specific metric value
```

---

## 14. Final Project Structure

```
bookstore-api/
├── .github/
│   └── workflows/
│       └── ci.yml                            ← GitHub Actions pipeline
├── Dockerfile                                ← Docker image definition
├── docker-compose.yml                        ← Local dev environment
├── .dockerignore
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/yourname/bookstore/
    │   │   ├── BookstoreApiApplication.java
    │   │   ├── controller/
    │   │   │   ├── AuthController.java
    │   │   │   └── BookController.java
    │   │   ├── service/
    │   │   │   ├── AuthService.java
    │   │   │   └── BookService.java
    │   │   ├── repository/
    │   │   │   ├── BookRepository.java
    │   │   │   └── UserRepository.java
    │   │   ├── model/
    │   │   │   ├── Book.java
    │   │   │   ├── User.java
    │   │   │   └── Role.java
    │   │   ├── dto/
    │   │   │   ├── ApiResponse.java
    │   │   │   ├── BookRequest.java
    │   │   │   ├── BookResponse.java
    │   │   │   ├── RegisterRequest.java
    │   │   │   ├── LoginRequest.java
    │   │   │   └── AuthResponse.java
    │   │   ├── security/
    │   │   │   ├── SecurityConfig.java
    │   │   │   ├── JwtService.java
    │   │   │   └── JwtAuthenticationFilter.java
    │   │   └── exception/
    │   │       ├── BookNotFoundException.java
    │   │       ├── EmailAlreadyExistsException.java
    │   │       └── GlobalExceptionHandler.java
    │   └── resources/
    │       ├── application.properties
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── application-test.properties
    │       └── db/migration/
    │           ├── V1__create_authors_table.sql
    │           ├── V2__create_books_table.sql
    │           ├── V3__create_categories_table.sql
    │           ├── V4__seed_initial_data.sql
    │           └── V5__create_users_table.sql
    └── test/
        └── java/com/yourname/bookstore/
            ├── service/
            │   └── BookServiceTest.java
            ├── repository/
            │   └── BookRepositoryTest.java
            ├── controller/
            │   └── BookControllerTest.java
            ├── integration/
            │   └── BookIntegrationTest.java
            └── util/
                └── BookTestDataBuilder.java
```

---

## 15. Knowledge Check & Graduation

- [ ] I understand the testing pyramid and the tradeoffs between unit, integration, and E2E tests
- [ ] I can write a unit test with Mockito — stub a dependency and verify it was called
- [ ] I use `@DataJpaTest` to test repositories against a real H2 database
- [ ] I use `@WebMvcTest` to test controllers with MockMvc — without starting a full server
- [ ] I use `@SpringBootTest` for end-to-end integration tests
- [ ] I can test secured endpoints using `@WithMockUser`
- [ ] I have a working `Dockerfile` that produces a runnable image
- [ ] I have a `docker-compose.yml` that starts the app and database together
- [ ] I can deploy the application to Railway or Render and access it via a public URL
- [ ] I have a GitHub Actions workflow that runs tests on every push
- [ ] I know what Spring Actuator is and how to expose health/info endpoints

---

## 🎓 Congratulations — You Are a Spring Boot Developer

You have built a complete, production-ready REST API from scratch:

| Feature                                     | Phase   |
| ------------------------------------------- | ------- |
| REST endpoints with proper HTTP methods     | Phase 3 |
| In-memory → real database with JPA          | Phase 4 |
| JWT authentication and role-based access    | Phase 5 |
| Input validation with clean error responses | Phase 5 |
| Unit, slice, and integration tests          | Phase 6 |
| Dockerized and deployed to the cloud        | Phase 6 |
| CI/CD pipeline with GitHub Actions          | Phase 6 |

### What to build next

- Add **refresh tokens** for better JWT security
- Add **Redis** for caching (Spring Cache abstraction)
- Add **rate limiting** with Bucket4j
- Build a **second microservice** and connect them with **Spring Cloud**
- Add **Swagger/OpenAPI** documentation with SpringDoc
- Explore **reactive programming** with Spring WebFlux

---

**[← Back to Main README](../README.md)**

---

_Phase 6 of 6 — Spring Boot Zero to Hero. You made it. 🌱→🌳_
