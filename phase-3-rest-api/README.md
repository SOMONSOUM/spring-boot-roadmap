# Phase 3 — Building REST APIs

> **Goal:** Build a complete CRUD REST API for a Bookstore application using Spring MVC. By the end of this phase you will have all the HTTP endpoints working with in-memory data, ready to plug into a database in Phase 4.

---

## 📋 Table of Contents

1. [What Is REST?](#1-what-is-rest)
2. [HTTP Methods & Status Codes](#2-http-methods--status-codes)
3. [Project Setup — Bookstore API](#3-project-setup--bookstore-api)
4. [Project Structure](#4-project-structure)
5. [The Model Layer](#5-the-model-layer)
6. [The Service Layer](#6-the-service-layer)
7. [The Controller Layer](#7-the-controller-layer)
8. [Request Mapping Annotations](#8-request-mapping-annotations)
9. [ResponseEntity — Taking Control of Responses](#9-responseentity--taking-control-of-responses)
10. [API Response Wrapper](#10-api-response-wrapper)
11. [Testing with Postman](#11-testing-with-postman)
12. [Project on GitHub](#12-project-on-github)
13. [Knowledge Check](#13-knowledge-check)

---

## 1. What Is REST?

**REST (Representational State Transfer)** is an architectural style for building web APIs. A REST API communicates over HTTP and treats everything as a _resource_.

### REST Principles

| Principle             | What it means                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| **Stateless**         | Each request contains all the information needed. The server stores no session state between requests. |
| **Resource-based**    | URLs represent nouns (things), not verbs (actions). `/books` not `/getBooks`                           |
| **Uniform interface** | HTTP methods (GET, POST, PUT, DELETE) define the action                                                |
| **Client-Server**     | Client and server are separate — the client only cares about the interface, not the implementation     |

### REST URL Design

```
GET    /books           → get all books
GET    /books/42        → get book with id 42
POST   /books           → create a new book
PUT    /books/42        → replace book 42 entirely
PATCH  /books/42        → partially update book 42
DELETE /books/42        → delete book 42

Nested resources:
GET    /books/42/reviews     → all reviews for book 42
POST   /books/42/reviews     → add a review to book 42
```

---

## 2. HTTP Methods & Status Codes

### HTTP Methods

| Method | Purpose          | Has Body? | Idempotent? |
| ------ | ---------------- | --------- | ----------- |
| GET    | Read resource    | No        | Yes         |
| POST   | Create resource  | Yes       | No          |
| PUT    | Replace resource | Yes       | Yes         |
| PATCH  | Partially update | Yes       | No          |
| DELETE | Remove resource  | No        | Yes         |

_Idempotent = calling it multiple times has the same effect as calling it once._

### HTTP Status Codes You Must Know

```
2xx — Success
  200 OK               → successful GET or PUT
  201 Created          → successful POST (return with Location header)
  204 No Content       → successful DELETE (no body)

3xx — Redirection
  301 Moved Permanently

4xx — Client Errors (the client did something wrong)
  400 Bad Request      → malformed request, validation failed
  401 Unauthorized     → not authenticated (no token)
  403 Forbidden        → authenticated but not allowed
  404 Not Found        → resource does not exist
  409 Conflict         → duplicate resource (e.g. email already registered)
  422 Unprocessable    → request is syntactically valid but semantically wrong

5xx — Server Errors (something went wrong on our side)
  500 Internal Server Error → unhandled exception
  503 Service Unavailable   → server is down or overloaded
```

---

## 3. Project Setup — Bookstore API

Generate a new project at [start.spring.io](https://start.spring.io):

| Field        | Value              |
| ------------ | ------------------ |
| Artifact     | `bookstore-api`    |
| Dependencies | Spring Web, Lombok |

### Add Lombok to `pom.xml`

Lombok generates boilerplate code (getters, setters, constructors) at compile time via annotations.

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

In IntelliJ: File → Settings → Plugins → search "Lombok" → install and restart.

---

## 4. Project Structure

Organise your code by layer, not by feature (at this scale):

```
bookstore-api/
└── src/main/java/com/yourname/bookstore/
    ├── BookstoreApiApplication.java    ← Entry point
    │
    ├── model/                          ← Data classes (entities/DTOs)
    │   ├── Book.java
    │   └── Author.java
    │
    ├── dto/                            ← Data Transfer Objects (request/response shapes)
    │   ├── BookRequest.java
    │   ├── BookResponse.java
    │   └── ApiResponse.java
    │
    ├── service/                        ← Business logic
    │   └── BookService.java
    │
    ├── controller/                     ← HTTP layer
    │   └── BookController.java
    │
    └── exception/                      ← Custom exceptions
        └── BookNotFoundException.java
```

---

## 5. The Model Layer

```java
// src/main/java/com/yourname/bookstore/model/Book.java
package com.yourname.bookstore.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDate;

@Data               // generates getters, setters, equals, hashCode, toString
@Builder            // generates a builder pattern: Book.builder().title("...").build()
@NoArgsConstructor  // generates no-arg constructor
@AllArgsConstructor // generates all-arg constructor
public class Book {
    private Long id;
    private String title;
    private String author;
    private String isbn;
    private double price;
    private String genre;
    private LocalDate publishedDate;
    private boolean available;
}
```

### DTOs (Data Transfer Objects)

DTOs separate your internal data model from what you expose in your API. This is important: you may have fields in your model that you never want to expose (like passwords, internal IDs, audit fields).

```java
// src/main/java/com/yourname/bookstore/dto/BookRequest.java
// What the client sends when creating or updating a book
package com.yourname.bookstore.dto;

import lombok.Data;
import java.time.LocalDate;

@Data
public class BookRequest {
    private String title;
    private String author;
    private String isbn;
    private double price;
    private String genre;
    private LocalDate publishedDate;
}
```

```java
// src/main/java/com/yourname/bookstore/dto/BookResponse.java
// What we return to the client
package com.yourname.bookstore.dto;

import lombok.Builder;
import lombok.Data;
import java.time.LocalDate;

@Data
@Builder
public class BookResponse {
    private Long id;
    private String title;
    private String author;
    private String isbn;
    private double price;
    private String genre;
    private LocalDate publishedDate;
    private boolean available;
}
```

---

## 6. The Service Layer

The service holds business logic and sits between the controller and data access. In this phase, we use a `Map` to simulate a database (replaced by a real JPA repository in Phase 4).

```java
// src/main/java/com/yourname/bookstore/service/BookService.java
package com.yourname.bookstore.service;

import com.yourname.bookstore.dto.BookRequest;
import com.yourname.bookstore.dto.BookResponse;
import com.yourname.bookstore.exception.BookNotFoundException;
import com.yourname.bookstore.model.Book;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.atomic.AtomicLong;
import java.util.stream.Collectors;

@Service
public class BookService {

    private static final Logger log = LoggerFactory.getLogger(BookService.class);

    // In-memory store — replaced by JPA in Phase 4
    private final Map<Long, Book> bookStore = new HashMap<>();
    private final AtomicLong idCounter = new AtomicLong(1);

    public List<BookResponse> getAllBooks() {
        log.debug("Fetching all books, count: {}", bookStore.size());
        return bookStore.values().stream()
                .map(this::toResponse)
                .collect(Collectors.toList());
    }

    public BookResponse getBookById(Long id) {
        Book book = findBookOrThrow(id);
        return toResponse(book);
    }

    public BookResponse createBook(BookRequest request) {
        Long id = idCounter.getAndIncrement();
        Book book = Book.builder()
                .id(id)
                .title(request.getTitle())
                .author(request.getAuthor())
                .isbn(request.getIsbn())
                .price(request.getPrice())
                .genre(request.getGenre())
                .publishedDate(request.getPublishedDate())
                .available(true)
                .build();
        bookStore.put(id, book);
        log.info("Created book with id: {}", id);
        return toResponse(book);
    }

    public BookResponse updateBook(Long id, BookRequest request) {
        Book existing = findBookOrThrow(id);
        Book updated = Book.builder()
                .id(id)
                .title(request.getTitle())
                .author(request.getAuthor())
                .isbn(request.getIsbn())
                .price(request.getPrice())
                .genre(request.getGenre())
                .publishedDate(request.getPublishedDate())
                .available(existing.isAvailable())
                .build();
        bookStore.put(id, updated);
        log.info("Updated book with id: {}", id);
        return toResponse(updated);
    }

    public void deleteBook(Long id) {
        findBookOrThrow(id);  // throws 404 if not found
        bookStore.remove(id);
        log.info("Deleted book with id: {}", id);
    }

    public List<BookResponse> searchBooks(String genre, String author) {
        return bookStore.values().stream()
                .filter(b -> genre == null || genre.equalsIgnoreCase(b.getGenre()))
                .filter(b -> author == null || b.getAuthor().toLowerCase().contains(author.toLowerCase()))
                .map(this::toResponse)
                .collect(Collectors.toList());
    }

    // Private helpers

    private Book findBookOrThrow(Long id) {
        Book book = bookStore.get(id);
        if (book == null) {
            throw new BookNotFoundException(id);
        }
        return book;
    }

    private BookResponse toResponse(Book book) {
        return BookResponse.builder()
                .id(book.getId())
                .title(book.getTitle())
                .author(book.getAuthor())
                .isbn(book.getIsbn())
                .price(book.getPrice())
                .genre(book.getGenre())
                .publishedDate(book.getPublishedDate())
                .available(book.isAvailable())
                .build();
    }
}
```

---

## 7. The Controller Layer

```java
// src/main/java/com/yourname/bookstore/controller/BookController.java
package com.yourname.bookstore.controller;

import com.yourname.bookstore.dto.ApiResponse;
import com.yourname.bookstore.dto.BookRequest;
import com.yourname.bookstore.dto.BookResponse;
import com.yourname.bookstore.service.BookService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    // GET /api/v1/books
    @GetMapping
    public ResponseEntity<ApiResponse<List<BookResponse>>> getAllBooks() {
        List<BookResponse> books = bookService.getAllBooks();
        return ResponseEntity.ok(ApiResponse.success("Books retrieved", books));
    }

    // GET /api/v1/books/1
    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<BookResponse>> getBookById(@PathVariable Long id) {
        BookResponse book = bookService.getBookById(id);
        return ResponseEntity.ok(ApiResponse.success("Book found", book));
    }

    // GET /api/v1/books/search?genre=Fiction&author=Tolkien
    @GetMapping("/search")
    public ResponseEntity<ApiResponse<List<BookResponse>>> searchBooks(
            @RequestParam(required = false) String genre,
            @RequestParam(required = false) String author) {
        List<BookResponse> books = bookService.searchBooks(genre, author);
        return ResponseEntity.ok(ApiResponse.success("Search results", books));
    }

    // POST /api/v1/books
    @PostMapping
    public ResponseEntity<ApiResponse<BookResponse>> createBook(@RequestBody BookRequest request) {
        BookResponse created = bookService.createBook(request);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponse.success("Book created", created));
    }

    // PUT /api/v1/books/1
    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<BookResponse>> updateBook(
            @PathVariable Long id,
            @RequestBody BookRequest request) {
        BookResponse updated = bookService.updateBook(id, request);
        return ResponseEntity.ok(ApiResponse.success("Book updated", updated));
    }

    // DELETE /api/v1/books/1
    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse<Void>> deleteBook(@PathVariable Long id) {
        bookService.deleteBook(id);
        return ResponseEntity.ok(ApiResponse.success("Book deleted", null));
    }
}
```

---

## 8. Request Mapping Annotations

```java
// @RequestMapping — maps a URL path and/or HTTP method to a handler method
@RequestMapping(value = "/books", method = RequestMethod.GET)  // verbose form

// Shortcut annotations (use these)
@GetMapping("/books")
@PostMapping("/books")
@PutMapping("/books/{id}")
@PatchMapping("/books/{id}")
@DeleteMapping("/books/{id}")

// Class-level mapping — applies prefix to all methods in the class
@RestController
@RequestMapping("/api/v1")
public class BookController {
    @GetMapping("/books")   // maps to GET /api/v1/books
    public ... getAllBooks() {}
}

// Path variables — extract values from the URL path
@GetMapping("/books/{id}/reviews/{reviewId}")
public ... getReview(@PathVariable Long id, @PathVariable Long reviewId) {}

// Request parameters — from the query string ?genre=Fiction&page=0
@GetMapping("/books")
public ... getBooks(
    @RequestParam(required = false) String genre,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "10") int size) {}

// Request body — JSON body deserialized into a Java object
@PostMapping("/books")
public ... createBook(@RequestBody BookRequest request) {}

// Request headers — read HTTP headers
@GetMapping("/books")
public ... getBooks(@RequestHeader("Authorization") String token) {}
```

---

## 9. ResponseEntity — Taking Control of Responses

`ResponseEntity<T>` lets you control the HTTP status code, headers, and body of your response.

```java
// Return 200 OK with a body
return ResponseEntity.ok(body);

// Return 201 Created with a body
return ResponseEntity.status(HttpStatus.CREATED).body(body);

// Return 204 No Content (for deletes)
return ResponseEntity.noContent().build();

// Return 404 Not Found
return ResponseEntity.notFound().build();

// Return 400 Bad Request with an error message
return ResponseEntity.badRequest().body("Invalid input");

// Add custom headers
return ResponseEntity.ok()
    .header("X-Custom-Header", "value")
    .body(body);

// Full builder form
return ResponseEntity
    .status(HttpStatus.CREATED)
    .header("Location", "/api/v1/books/" + id)
    .body(response);
```

---

## 10. API Response Wrapper

A consistent response envelope makes your API predictable for clients.

```java
// src/main/java/com/yourname/bookstore/dto/ApiResponse.java
package com.yourname.bookstore.dto;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;
    private LocalDateTime timestamp;

    public static <T> ApiResponse<T> success(String message, T data) {
        return ApiResponse.<T>builder()
                .success(true)
                .message(message)
                .data(data)
                .timestamp(LocalDateTime.now())
                .build();
    }

    public static <T> ApiResponse<T> error(String message) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .data(null)
                .timestamp(LocalDateTime.now())
                .build();
    }
}
```

Every response from your API now looks like:

```json
{
  "success": true,
  "message": "Book found",
  "data": {
    "id": 1,
    "title": "Clean Code",
    "author": "Robert Martin",
    "price": 35.99
  },
  "timestamp": "2025-05-06T10:30:00"
}
```

### Custom Exception

```java
// src/main/java/com/yourname/bookstore/exception/BookNotFoundException.java
package com.yourname.bookstore.exception;

public class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(Long id) {
        super("Book with id " + id + " was not found");
    }
}
```

### Global Exception Handler

```java
// src/main/java/com/yourname/bookstore/exception/GlobalExceptionHandler.java
package com.yourname.bookstore.exception;

import com.yourname.bookstore.dto.ApiResponse;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice   // applies to all @RestController classes
public class GlobalExceptionHandler {

    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleBookNotFound(BookNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleGenericException(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("An unexpected error occurred"));
    }
}
```

---

## 11. Testing with Postman

### Create a Postman Collection

1. Open Postman → New Collection → name it "Bookstore API"
2. Add the following requests:

**Create a Book**

```
POST http://localhost:8080/api/v1/books
Content-Type: application/json

{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "978-0132350884",
  "price": 35.99,
  "genre": "Technology",
  "publishedDate": "2008-08-01"
}
```

**Get All Books**

```
GET http://localhost:8080/api/v1/books
```

**Get Book by ID**

```
GET http://localhost:8080/api/v1/books/1
```

**Search Books**

```
GET http://localhost:8080/api/v1/books/search?genre=Technology
```

**Update a Book**

```
PUT http://localhost:8080/api/v1/books/1
Content-Type: application/json

{
  "title": "Clean Code — 2nd Edition",
  "author": "Robert C. Martin",
  "isbn": "978-0132350884",
  "price": 39.99,
  "genre": "Technology",
  "publishedDate": "2008-08-01"
}
```

**Delete a Book**

```
DELETE http://localhost:8080/api/v1/books/1
```

**Get Non-Existent Book (expect 404)**

```
GET http://localhost:8080/api/v1/books/999
```

---

## 12. Project on GitHub

### Recommended GitHub repository structure

```
spring-boot-zero-to-hero/
└── phase-3-rest-api/
    └── bookstore-api/
        ├── pom.xml
        ├── README.md               ← brief description and how to run
        └── src/
            └── main/java/...
```

### Add a `README.md` to your project root

````markdown
# Bookstore REST API — Phase 3

A CRUD REST API for managing books. Built with Spring Boot 3. Data stored in memory (no database yet — Phase 4 adds JPA).

## Run

```bash
mvn spring-boot:run
```
````

API runs at: http://localhost:8080/api/v1

## Endpoints

| Method | Endpoint             | Description            |
| ------ | -------------------- | ---------------------- |
| GET    | /api/v1/books        | Get all books          |
| GET    | /api/v1/books/{id}   | Get book by ID         |
| GET    | /api/v1/books/search | Search by genre/author |
| POST   | /api/v1/books        | Create a book          |
| PUT    | /api/v1/books/{id}   | Update a book          |
| DELETE | /api/v1/books/{id}   | Delete a book          |

````

### Git workflow for this phase

```bash
git init
# create .gitignore first (see below)
git add .
git commit -m "feat(phase3): bookstore REST API with in-memory storage"
git push
````

### `.gitignore`

```
target/
.idea/
*.iml
.DS_Store
*.log
application-prod.properties
```

---

## 13. Knowledge Check

- [ ] I understand what REST is and can design a URL scheme for a new resource
- [ ] I know which HTTP method and status code to use for each operation (GET/POST/PUT/DELETE)
- [ ] I understand the role of `@RestController`, `@RequestMapping`, `@GetMapping`, etc.
- [ ] I can extract data from the URL path (`@PathVariable`), query string (`@RequestParam`), and request body (`@RequestBody`)
- [ ] I understand why we use DTOs instead of exposing model classes directly
- [ ] I can control the HTTP status code and headers using `ResponseEntity`
- [ ] I have a `@RestControllerAdvice` that catches exceptions and returns clean JSON errors
- [ ] I can test all my endpoints with Postman and get the expected responses

---

## ✅ Phase 3 Complete

You now have a working REST API with proper structure, clean response envelopes, and error handling. In Phase 4, we replace the in-memory map with a real database using Spring Data JPA.

**[→ Continue to Phase 4: Database & JPA](../phase-4-database-jpa/README.md)**

---

_Phase 3 of 6 — Spring Boot Zero to Hero_
