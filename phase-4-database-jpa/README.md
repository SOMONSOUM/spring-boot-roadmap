# Phase 4 — Database & Persistence with Spring Data JPA

> **Goal:** Replace the in-memory map from Phase 3 with a real database. You will learn Spring Data JPA, define entities, write repository queries, add pagination and filtering, and manage database schema changes with Flyway.

---

## 📋 Table of Contents

1. [How Spring Data JPA Works](#1-how-spring-data-jpa-works)
2. [Dependencies to Add](#2-dependencies-to-add)
3. [Database Setup](#3-database-setup)
4. [Defining Your Entity](#4-defining-your-entity)
5. [JPA Relationships](#5-jpa-relationships)
6. [Repository Layer](#6-repository-layer)
7. [Updating the Service Layer](#7-updating-the-service-layer)
8. [Pagination and Sorting](#8-pagination-and-sorting)
9. [Database Migrations with Flyway](#9-database-migrations-with-flyway)
10. [Seeding Initial Data](#10-seeding-initial-data)
11. [H2 Console for Development](#11-h2-console-for-development)
12. [Project Structure](#12-project-structure)
13. [Knowledge Check](#13-knowledge-check)

---

## 1. How Spring Data JPA Works

**JPA (Java Persistence API)** is a specification for mapping Java objects to database tables. **Hibernate** is the most popular implementation of JPA. **Spring Data JPA** wraps Hibernate and makes the common operations so easy that most of the time you write zero SQL.

```
Your Code (Java objects)
        ↓
  Spring Data JPA       ← provides repositories with CRUD out of the box
        ↓
   Hibernate (ORM)      ← translates Java ↔ SQL automatically
        ↓
  JDBC (Java DB API)    ← sends SQL to the database
        ↓
   Database (PostgreSQL, MySQL, H2)
```

### Why is this powerful?

```java
// Without Spring Data JPA — you write all this
Connection conn = DriverManager.getConnection(...);
PreparedStatement ps = conn.prepareStatement("SELECT * FROM books WHERE id = ?");
ps.setLong(1, id);
ResultSet rs = ps.executeQuery();
Book book = new Book();
book.setId(rs.getLong("id"));
book.setTitle(rs.getString("title"));
// ...

// With Spring Data JPA — all of the above in ONE line
Optional<Book> book = bookRepository.findById(id);
```

---

## 2. Dependencies to Add

Add to your `pom.xml`:

```xml
<!-- Spring Data JPA + Hibernate -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- PostgreSQL driver (for production/dev) -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- H2 in-memory database (for tests and quick local dev) -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Flyway for database migrations -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- Flyway PostgreSQL support (required for Spring Boot 3.x) -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

---

## 3. Database Setup

### Option A — PostgreSQL (recommended for real development)

Install PostgreSQL locally:

```bash
# macOS
brew install postgresql@15
brew services start postgresql@15

# Ubuntu
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql

# Create database and user
psql -U postgres
CREATE DATABASE bookstore;
CREATE USER bookstore_user WITH PASSWORD 'bookstore_pass';
GRANT ALL PRIVILEGES ON DATABASE bookstore TO bookstore_user;
\q
```

Configure `application-dev.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bookstore
spring.datasource.username=bookstore_user
spring.datasource.password=bookstore_pass
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=validate   # let Flyway manage schema
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Flyway
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
```

### Option B — H2 in-memory (quick start, no install needed)

```properties
# application-dev.properties
spring.datasource.url=jdbc:h2:mem:bookstore;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

---

## 4. Defining Your Entity

An `@Entity` class maps directly to a database table. Each field maps to a column.

```java
// src/main/java/com/yourname/bookstore/model/Book.java
package com.yourname.bookstore.model;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import java.time.LocalDate;
import java.time.LocalDateTime;

@Entity
@Table(name = "books",
    uniqueConstraints = @UniqueConstraint(name = "uk_books_isbn", columnNames = "isbn"))
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // AUTO_INCREMENT in DB
    private Long id;

    @Column(nullable = false, length = 255)
    private String title;

    @Column(nullable = false, length = 150)
    private String author;

    @Column(unique = true, length = 20)
    private String isbn;

    @Column(nullable = false, precision = 10, scale = 2)
    private double price;

    @Column(length = 100)
    private String genre;

    @Column(name = "published_date")
    private LocalDate publishedDate;

    @Column(nullable = false)
    @Builder.Default
    private boolean available = true;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "author_id")
    private Author authorEntity;   // relationship to Author (see below)

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

### JPA Column Annotations Summary

| Annotation           | Purpose                                             |
| -------------------- | --------------------------------------------------- |
| `@Entity`            | Marks class as a JPA entity (maps to a table)       |
| `@Table(name="...")` | Custom table name                                   |
| `@Id`                | Primary key field                                   |
| `@GeneratedValue`    | Auto-generate the ID (IDENTITY = DB auto-increment) |
| `@Column`            | Customise column — name, length, nullable, unique   |
| `@CreationTimestamp` | Set automatically on insert                         |
| `@UpdateTimestamp`   | Set automatically on update                         |

---

## 5. JPA Relationships

### @ManyToOne — many books, one author

```java
// One Author can have many Books
// Book side — "many" side
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "author_id", nullable = false)
private Author author;
```

### @OneToMany — one author, many books

```java
// Author entity
@Entity
@Table(name = "authors")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true)
    private String email;

    // One author has many books
    // mappedBy = the field name in Book that owns the relationship
    @OneToMany(mappedBy = "author", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Book> books = new ArrayList<>();
}
```

### @ManyToMany — books and categories

```java
@Entity
@Table(name = "books")
public class Book {
    // ...

    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
        name = "book_categories",             // join table name
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "category_id")
    )
    private Set<Category> categories = new HashSet<>();
}
```

### FetchType: LAZY vs EAGER

```
LAZY (default for @OneToMany, @ManyToMany):
  Related data is NOT loaded until you access the field.
  Good for performance — only load what you need.

EAGER (default for @ManyToOne, @OneToOne):
  Related data IS loaded immediately with the main query.
  Can cause N+1 query problems at scale.

Rule: Use LAZY everywhere. Use JOIN FETCH in queries when you need the related data.
```

---

## 6. Repository Layer

`JpaRepository<Entity, IDType>` gives you CRUD for free — no implementation needed.

```java
// src/main/java/com/yourname/bookstore/repository/BookRepository.java
package com.yourname.bookstore.repository;

import com.yourname.bookstore.model.Book;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface BookRepository extends JpaRepository<Book, Long> {

    // ── Derived queries (Spring Data generates SQL from method name) ──

    // SELECT * FROM books WHERE genre = ?
    List<Book> findByGenre(String genre);

    // SELECT * FROM books WHERE author LIKE '%?%' (case-insensitive)
    List<Book> findByAuthorContainingIgnoreCase(String author);

    // SELECT * FROM books WHERE genre = ? AND available = true
    List<Book> findByGenreAndAvailableTrue(String genre);

    // SELECT * FROM books WHERE isbn = ?
    Optional<Book> findByIsbn(String isbn);

    // SELECT * FROM books WHERE price BETWEEN ? AND ?
    List<Book> findByPriceBetween(double min, double max);

    // ── Custom JPQL queries ──

    // JPQL: operates on Java class names and field names, not table/column names
    @Query("SELECT b FROM Book b WHERE " +
           "(:genre IS NULL OR LOWER(b.genre) = LOWER(:genre)) AND " +
           "(:author IS NULL OR LOWER(b.author) LIKE LOWER(CONCAT('%', :author, '%')))")
    Page<Book> searchBooks(@Param("genre") String genre,
                           @Param("author") String author,
                           Pageable pageable);

    // ── Native SQL query ──
    @Query(value = "SELECT * FROM books WHERE price < :maxPrice ORDER BY price ASC",
           nativeQuery = true)
    List<Book> findCheaperThan(@Param("maxPrice") double maxPrice);

    // ── Exists check ──
    boolean existsByIsbn(String isbn);

    // ── Count ──
    long countByGenre(String genre);
}
```

### Built-in JpaRepository methods

```java
// All of these come for free — you write zero SQL

bookRepository.findAll();                          // SELECT * FROM books
bookRepository.findById(1L);                       // SELECT * FROM books WHERE id = 1
bookRepository.save(book);                         // INSERT or UPDATE
bookRepository.saveAll(List.of(book1, book2));     // batch INSERT
bookRepository.deleteById(1L);                     // DELETE FROM books WHERE id = 1
bookRepository.count();                            // SELECT COUNT(*) FROM books
bookRepository.existsById(1L);                     // SELECT COUNT(*) > 0 FROM books WHERE id = 1
bookRepository.findAll(Sort.by("title"));          // SELECT * FROM books ORDER BY title
bookRepository.findAll(PageRequest.of(0, 10));     // paginated query
```

---

## 7. Updating the Service Layer

Replace the `HashMap` from Phase 3 with the JPA repository:

```java
// src/main/java/com/yourname/bookstore/service/BookService.java
package com.yourname.bookstore.service;

import com.yourname.bookstore.dto.BookRequest;
import com.yourname.bookstore.dto.BookResponse;
import com.yourname.bookstore.exception.BookNotFoundException;
import com.yourname.bookstore.exception.DuplicateIsbnException;
import com.yourname.bookstore.model.Book;
import com.yourname.bookstore.repository.BookRepository;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@Transactional(readOnly = true)   // all methods are read-only by default
public class BookService {

    private final BookRepository bookRepository;

    public BookService(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
    }

    public List<BookResponse> getAllBooks() {
        return bookRepository.findAll()
                .stream()
                .map(this::toResponse)
                .toList();
    }

    public BookResponse getBookById(Long id) {
        Book book = bookRepository.findById(id)
                .orElseThrow(() -> new BookNotFoundException(id));
        return toResponse(book);
    }

    @Transactional   // overrides class-level readOnly=true — writes to DB
    public BookResponse createBook(BookRequest request) {
        if (bookRepository.existsByIsbn(request.getIsbn())) {
            throw new DuplicateIsbnException(request.getIsbn());
        }
        Book book = toEntity(request);
        Book saved = bookRepository.save(book);
        return toResponse(saved);
    }

    @Transactional
    public BookResponse updateBook(Long id, BookRequest request) {
        Book existing = bookRepository.findById(id)
                .orElseThrow(() -> new BookNotFoundException(id));

        existing.setTitle(request.getTitle());
        existing.setAuthor(request.getAuthor());
        existing.setIsbn(request.getIsbn());
        existing.setPrice(request.getPrice());
        existing.setGenre(request.getGenre());
        existing.setPublishedDate(request.getPublishedDate());

        // No need to call save() — Hibernate detects changes to managed entities
        return toResponse(existing);
    }

    @Transactional
    public void deleteBook(Long id) {
        if (!bookRepository.existsById(id)) {
            throw new BookNotFoundException(id);
        }
        bookRepository.deleteById(id);
    }

    public Page<BookResponse> searchBooks(String genre, String author, int page, int size) {
        Pageable pageable = PageRequest.of(page, size, Sort.by("title").ascending());
        return bookRepository.searchBooks(genre, author, pageable)
                .map(this::toResponse);
    }

    // ── Private mappers ──

    private Book toEntity(BookRequest req) {
        return Book.builder()
                .title(req.getTitle())
                .author(req.getAuthor())
                .isbn(req.getIsbn())
                .price(req.getPrice())
                .genre(req.getGenre())
                .publishedDate(req.getPublishedDate())
                .available(true)
                .build();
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
                .createdAt(book.getCreatedAt())
                .build();
    }
}
```

---

## 8. Pagination and Sorting

```java
// Controller with pagination
@GetMapping
public ResponseEntity<ApiResponse<Page<BookResponse>>> getAllBooks(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "title") String sortBy,
        @RequestParam(defaultValue = "asc") String direction) {

    Sort sort = direction.equalsIgnoreCase("desc")
            ? Sort.by(sortBy).descending()
            : Sort.by(sortBy).ascending();

    Pageable pageable = PageRequest.of(page, size, sort);
    Page<BookResponse> books = bookService.getAllBooks(pageable);
    return ResponseEntity.ok(ApiResponse.success("Books retrieved", books));
}
```

The `Page<T>` response from Spring includes:

```json
{
  "content": [ ... ],
  "totalElements": 150,
  "totalPages": 15,
  "size": 10,
  "number": 0,
  "first": true,
  "last": false
}
```

Client call:

```
GET /api/v1/books?page=0&size=10&sortBy=price&direction=desc
```

---

## 9. Database Migrations with Flyway

Flyway tracks which SQL scripts have been applied to your database. Every schema change goes in a numbered migration file — never edit your DB schema by hand.

### Setup

```
src/main/resources/
└── db/
    └── migration/
        ├── V1__create_authors_table.sql
        ├── V2__create_books_table.sql
        ├── V3__create_categories_table.sql
        └── V4__seed_initial_data.sql
```

> Naming convention: `V{number}__{description}.sql` — the double underscore is required.

### Migration Files

```sql
-- V1__create_authors_table.sql
CREATE TABLE authors (
    id         BIGSERIAL PRIMARY KEY,
    name       VARCHAR(150) NOT NULL,
    email      VARCHAR(255) UNIQUE,
    bio        TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

```sql
-- V2__create_books_table.sql
CREATE TABLE books (
    id             BIGSERIAL PRIMARY KEY,
    title          VARCHAR(255) NOT NULL,
    author         VARCHAR(150) NOT NULL,
    isbn           VARCHAR(20) UNIQUE,
    price          NUMERIC(10, 2) NOT NULL DEFAULT 0.00,
    genre          VARCHAR(100),
    published_date DATE,
    available      BOOLEAN NOT NULL DEFAULT TRUE,
    author_id      BIGINT REFERENCES authors(id) ON DELETE SET NULL,
    created_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_books_genre ON books(genre);
CREATE INDEX idx_books_author ON books(author);
```

```sql
-- V3__create_categories_table.sql
CREATE TABLE categories (
    id   BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE book_categories (
    book_id     BIGINT NOT NULL REFERENCES books(id) ON DELETE CASCADE,
    category_id BIGINT NOT NULL REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (book_id, category_id)
);
```

Flyway runs these scripts in order at startup. Once applied, a script is never run again (Flyway tracks them in a `flyway_schema_history` table).

---

## 10. Seeding Initial Data

```sql
-- V4__seed_initial_data.sql
INSERT INTO authors (name, email) VALUES
    ('Robert C. Martin', 'uncle.bob@example.com'),
    ('Martin Fowler', 'martin@example.com'),
    ('Joshua Bloch', 'bloch@example.com');

INSERT INTO books (title, author, isbn, price, genre, published_date, author_id) VALUES
    ('Clean Code', 'Robert C. Martin', '978-0132350884', 35.99, 'Technology', '2008-08-01', 1),
    ('Refactoring', 'Martin Fowler', '978-0201485677', 45.00, 'Technology', '1999-07-08', 2),
    ('Effective Java', 'Joshua Bloch', '978-0134685991', 49.99, 'Technology', '2018-01-06', 3),
    ('The Pragmatic Programmer', 'David Thomas', '978-0135957059', 42.00, 'Technology', '2019-09-13', null);
```

---

## 11. H2 Console for Development

When using H2, you can browse your in-memory database via a web UI.

```properties
# application-dev.properties (H2 only)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

Open: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)

Use:

- JDBC URL: `jdbc:h2:mem:bookstore`
- Username: `sa`
- Password: (empty)

---

## 12. Project Structure

```
bookstore-api/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/yourname/bookstore/
    │   │   ├── BookstoreApiApplication.java
    │   │   ├── controller/
    │   │   │   └── BookController.java
    │   │   ├── service/
    │   │   │   └── BookService.java
    │   │   ├── repository/
    │   │   │   └── BookRepository.java
    │   │   ├── model/
    │   │   │   ├── Book.java
    │   │   │   └── Author.java
    │   │   ├── dto/
    │   │   │   ├── BookRequest.java
    │   │   │   ├── BookResponse.java
    │   │   │   └── ApiResponse.java
    │   │   └── exception/
    │   │       ├── BookNotFoundException.java
    │   │       ├── DuplicateIsbnException.java
    │   │       └── GlobalExceptionHandler.java
    │   └── resources/
    │       ├── application.properties
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       └── db/migration/
    │           ├── V1__create_authors_table.sql
    │           ├── V2__create_books_table.sql
    │           ├── V3__create_categories_table.sql
    │           └── V4__seed_initial_data.sql
    └── test/
        └── java/com/yourname/bookstore/
            └── repository/
                └── BookRepositoryTest.java
```

---

## 13. Knowledge Check

- [ ] I understand what JPA and Hibernate are and how they relate to each other
- [ ] I can annotate a class as a JPA entity with proper `@Column` constraints
- [ ] I know the difference between `@ManyToOne`, `@OneToMany`, and `@ManyToMany`
- [ ] I understand LAZY vs EAGER fetching and why LAZY is preferred
- [ ] I can use `JpaRepository` to perform CRUD without writing SQL
- [ ] I can write derived query methods (e.g. `findByGenreAndAvailableTrue`)
- [ ] I can write a custom `@Query` using JPQL
- [ ] I understand `@Transactional` and why writes need it
- [ ] I can add pagination using `Pageable` and `Page<T>`
- [ ] I know what Flyway does and can write a migration script

---

## ✅ Phase 4 Complete

Your API now persists data to a real database with proper schema migrations. In Phase 5, we add user authentication, input validation, and bulletproof error handling.

**[→ Continue to Phase 5: Security & Validation](../phase-5-security-validation/README.md)**

---

_Phase 4 of 6 — Spring Boot Zero to Hero_
