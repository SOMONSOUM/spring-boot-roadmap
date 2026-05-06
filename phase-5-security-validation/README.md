# Phase 5 — Security, Validation & Error Handling

> **Goal:** Add JWT-based authentication, role-based access control, request validation, and a complete global error handling strategy to the Bookstore API.

---

## 📋 Table of Contents

1. [Overview — What We Are Building](#1-overview--what-we-are-building)
2. [Dependencies](#2-dependencies)
3. [Bean Validation](#3-bean-validation)
4. [Custom Validators](#4-custom-validators)
5. [The User Entity & Repository](#5-the-user-entity--repository)
6. [Password Hashing](#6-password-hashing)
7. [JWT — What It Is and How It Works](#7-jwt--what-it-is-and-how-it-works)
8. [JWT Utility Class](#8-jwt-utility-class)
9. [Spring Security Configuration](#9-spring-security-configuration)
10. [Authentication Filter](#10-authentication-filter)
11. [Auth Endpoints — Register & Login](#11-auth-endpoints--register--login)
12. [Protecting Endpoints by Role](#12-protecting-endpoints-by-role)
13. [Complete Error Handling](#13-complete-error-handling)
14. [Security Best Practices](#14-security-best-practices)
15. [Knowledge Check](#15-knowledge-check)

---

## 1. Overview — What We Are Building

After this phase, your API will:

1. **Register** a user (hashed password stored in DB)
2. **Login** to receive a JWT access token
3. **Send the JWT** in the `Authorization: Bearer <token>` header for protected requests
4. **Spring Security** validates the token on every request
5. **Role-based access:** `USER` can read books, `ADMIN` can create/update/delete

```
Client                    Server
  │                          │
  │── POST /auth/register ──►│ Hash password, save user
  │◄── 201 Created ──────────│
  │                          │
  │── POST /auth/login ─────►│ Verify password, issue JWT
  │◄── 200 { token: "..." } ─│
  │                          │
  │── GET /api/v1/books ────►│ JwtAuthFilter validates token
  │   Authorization: Bearer  │ SecurityContext holds user
  │◄── 200 books list ───────│
```

---

## 2. Dependencies

Add to `pom.xml`:

```xml
<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- Bean Validation -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<!-- JWT library -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

---

## 3. Bean Validation

Bean Validation lets you declare rules directly on your DTO fields and validate them automatically in the controller.

```java
// src/main/java/com/yourname/bookstore/dto/BookRequest.java
package com.yourname.bookstore.dto;

import jakarta.validation.constraints.*;
import lombok.Data;
import java.time.LocalDate;

@Data
public class BookRequest {

    @NotBlank(message = "Title is required")
    @Size(min = 1, max = 255, message = "Title must be between 1 and 255 characters")
    private String title;

    @NotBlank(message = "Author is required")
    private String author;

    @Pattern(regexp = "^(97[89])\\d{10}$", message = "Invalid ISBN-13 format")
    private String isbn;

    @NotNull(message = "Price is required")
    @DecimalMin(value = "0.01", message = "Price must be greater than 0")
    @DecimalMax(value = "9999.99", message = "Price must not exceed 9999.99")
    private Double price;

    @Size(max = 100, message = "Genre must not exceed 100 characters")
    private String genre;

    @PastOrPresent(message = "Published date cannot be in the future")
    private LocalDate publishedDate;
}
```

Enable validation in your controller with `@Valid`:

```java
@PostMapping
public ResponseEntity<ApiResponse<BookResponse>> createBook(
        @Valid @RequestBody BookRequest request) {  // @Valid triggers validation
    BookResponse created = bookService.createBook(request);
    return ResponseEntity.status(HttpStatus.CREATED)
            .body(ApiResponse.success("Book created", created));
}
```

### Common Validation Annotations

| Annotation                    | Purpose                                          |
| ----------------------------- | ------------------------------------------------ |
| `@NotNull`                    | Field cannot be null                             |
| `@NotBlank`                   | String cannot be null or blank (whitespace only) |
| `@NotEmpty`                   | Collection/string cannot be null or empty        |
| `@Size(min, max)`             | String or collection size bounds                 |
| `@Min` / `@Max`               | Numeric bounds (integer)                         |
| `@DecimalMin` / `@DecimalMax` | Decimal bounds                                   |
| `@Email`                      | Must be a valid email format                     |
| `@Pattern(regexp)`            | Must match regex                                 |
| `@Past` / `@Future`           | Date must be in the past/future                  |
| `@PastOrPresent`              | Date must not be in the future                   |
| `@Positive`                   | Number must be > 0                               |
| `@PositiveOrZero`             | Number must be >= 0                              |

---

## 4. Custom Validators

When built-in annotations are not enough, create your own:

```java
// Custom annotation
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PasswordStrengthValidator.class)
public @interface StrongPassword {
    String message() default "Password must be at least 8 characters with a number and a special character";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validator logic
public class PasswordStrengthValidator implements ConstraintValidator<StrongPassword, String> {
    private static final String PASSWORD_REGEX =
        "^(?=.*[0-9])(?=.*[!@#$%^&*])(?=\\S+$).{8,}$";

    @Override
    public boolean isValid(String password, ConstraintValidatorContext context) {
        return password != null && password.matches(PASSWORD_REGEX);
    }
}
```

---

## 5. The User Entity & Repository

```java
// src/main/java/com/yourname/bookstore/model/User.java
package com.yourname.bookstore.model;

import jakarta.persistence.*;
import lombok.*;
import org.hibernate.annotations.CreationTimestamp;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.time.LocalDateTime;
import java.util.Collection;
import java.util.List;

@Entity
@Table(name = "users")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class User implements UserDetails {  // Spring Security's UserDetails interface

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String firstName;

    @Column(nullable = false)
    private String lastName;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private Role role = Role.USER;

    @Column(nullable = false)
    @Builder.Default
    private boolean enabled = true;

    @CreationTimestamp
    @Column(updatable = false)
    private LocalDateTime createdAt;

    // UserDetails implementation
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
    }

    @Override
    public String getUsername() {
        return email;  // we use email as username
    }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    @Override
    public boolean isEnabled() { return enabled; }
}
```

```java
// Role enum
public enum Role {
    USER, ADMIN
}
```

```java
// UserRepository
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

### Flyway migration for users

```sql
-- V5__create_users_table.sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    password   VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name  VARCHAR(100) NOT NULL,
    role       VARCHAR(20)  NOT NULL DEFAULT 'USER',
    enabled    BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 6. Password Hashing

**Never store plain-text passwords.** Use BCrypt — it is a one-way hashing algorithm with a configurable cost factor.

```java
// Spring Security provides BCryptPasswordEncoder as a Bean
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12); // cost factor 12
    }
}

// In your service — hash before saving
String hashed = passwordEncoder.encode(rawPassword);

// Verify — BCrypt handles the comparison correctly (timing-safe)
boolean matches = passwordEncoder.matches(rawPassword, storedHash);
```

---

## 7. JWT — What It Is and How It Works

A **JWT (JSON Web Token)** is a compact, URL-safe string that contains claims (assertions about a user) signed with a secret key.

```
Structure: header.payload.signature

Header: {"alg": "HS256", "typ": "JWT"}
Payload: {"sub": "alice@example.com", "role": "USER", "iat": 1715000000, "exp": 1715086400}
Signature: HMAC-SHA256(base64(header) + "." + base64(payload), secretKey)
```

The server issues a JWT on login. The client stores it and sends it with every subsequent request. The server validates the signature — no database lookup needed.

```
Login → Server returns JWT
         ↓
Client stores JWT (localStorage or memory)
         ↓
Client sends: Authorization: Bearer <jwt>
         ↓
Server validates signature, extracts claims
         ↓
Request proceeds if token is valid and not expired
```

---

## 8. JWT Utility Class

```java
// src/main/java/com/yourname/bookstore/security/JwtService.java
package com.yourname.bookstore.security;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

@Service
public class JwtService {

    @Value("${jwt.secret}")
    private String secretKey;

    @Value("${jwt.expiration}")
    private long expirationMs;   // e.g. 86400000 = 24 hours

    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("role", userDetails.getAuthorities().toString());
        return buildToken(claims, userDetails.getUsername(), expirationMs);
    }

    private String buildToken(Map<String, Object> claims, String subject, long expiration) {
        return Jwts.builder()
                .claims(claims)
                .subject(subject)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expiration))
                .signWith(getSignKey())
                .compact();
    }

    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    private boolean isTokenExpired(String token) {
        return extractClaim(token, Claims::getExpiration).before(new Date());
    }

    private <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parser()
                .verifyWith(getSignKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    private SecretKey getSignKey() {
        return Keys.hmacShaKeyFor(secretKey.getBytes());
    }
}
```

Add to `application.properties`:

```properties
# Use a long, random secret in production — never commit the real value to Git
jwt.secret=your-256-bit-secret-key-here-minimum-32-characters-long
jwt.expiration=86400000
```

> Store `jwt.secret` in environment variables or a secrets manager in production. Never commit it to Git.

---

## 9. Spring Security Configuration

```java
// src/main/java/com/yourname/bookstore/security/SecurityConfig.java
package com.yourname.bookstore.security;

import com.yourname.bookstore.repository.UserRepository;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity   // enables @PreAuthorize on controller methods
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;
    private final UserRepository userRepository;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthFilter, UserRepository userRepository) {
        this.jwtAuthFilter = jwtAuthFilter;
        this.userRepository = userRepository;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())        // REST APIs don't need CSRF
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))  // no server-side sessions
            .authorizeHttpRequests(auth -> auth
                // Public endpoints — no authentication needed
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/books/**").permitAll()
                .requestMatchers("/h2-console/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                // Admin-only endpoints
                .requestMatchers(HttpMethod.POST, "/api/v1/books").hasRole("ADMIN")
                .requestMatchers(HttpMethod.PUT, "/api/v1/books/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.DELETE, "/api/v1/books/**").hasRole("ADMIN")
                // Everything else requires authentication
                .anyRequest().authenticated()
            )
            .authenticationProvider(authenticationProvider())
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public UserDetailsService userDetailsService() {
        return email -> userRepository.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + email));
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService());
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

---

## 10. Authentication Filter

This filter runs before every request, validates the JWT if present, and sets the user in the Spring Security context.

```java
// src/main/java/com/yourname/bookstore/security/JwtAuthenticationFilter.java
package com.yourname.bookstore.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService, UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");

        // If no Bearer token, skip this filter
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        final String jwt = authHeader.substring(7);  // remove "Bearer " prefix
        final String userEmail;

        try {
            userEmail = jwtService.extractUsername(jwt);
        } catch (Exception e) {
            filterChain.doFilter(request, response);
            return;
        }

        // Only authenticate if not already authenticated
        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(userEmail);

            if (jwtService.isTokenValid(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                    );
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

---

## 11. Auth Endpoints — Register & Login

```java
// AuthController.java
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/register")
    public ResponseEntity<ApiResponse<UserResponse>> register(
            @Valid @RequestBody RegisterRequest request) {
        UserResponse user = authService.register(request);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponse.success("Registration successful", user));
    }

    @PostMapping("/login")
    public ResponseEntity<ApiResponse<AuthResponse>> login(
            @Valid @RequestBody LoginRequest request) {
        AuthResponse authResponse = authService.login(request);
        return ResponseEntity.ok(ApiResponse.success("Login successful", authResponse));
    }
}
```

```java
// AuthService.java
@Service
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    // constructor injection...

    @Transactional
    public UserResponse register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new EmailAlreadyExistsException(request.getEmail());
        }
        User user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword()))
                .firstName(request.getFirstName())
                .lastName(request.getLastName())
                .role(Role.USER)
                .build();
        User saved = userRepository.save(user);
        return toResponse(saved);
    }

    public AuthResponse login(LoginRequest request) {
        // This verifies email and password — throws if wrong
        authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(request.getEmail(), request.getPassword())
        );
        User user = userRepository.findByEmail(request.getEmail()).orElseThrow();
        String token = jwtService.generateToken(user);
        return new AuthResponse(token, "Bearer", user.getEmail(), user.getRole().name());
    }
}
```

---

## 12. Protecting Endpoints by Role

```java
// Method-level security with @PreAuthorize
@GetMapping("/admin/dashboard")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<AdminStats> getAdminDashboard() { ... }

@DeleteMapping("/{id}")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<Void> deleteBook(@PathVariable Long id) { ... }

// Only the owner or admin can update their profile
@PutMapping("/users/{id}")
@PreAuthorize("hasRole('ADMIN') or @userSecurity.isOwner(authentication, #id)")
public ResponseEntity<UserResponse> updateUser(@PathVariable Long id, ...) { ... }

// Get currently logged-in user
@GetMapping("/me")
public ResponseEntity<UserResponse> getCurrentUser(Authentication authentication) {
    User user = (User) authentication.getPrincipal();
    return ResponseEntity.ok(toResponse(user));
}
```

---

## 13. Complete Error Handling

```java
// GlobalExceptionHandler.java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 400 — Validation errors
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Map<String, String>>> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return ResponseEntity.badRequest()
                .body(ApiResponse.validationError("Validation failed", errors));
    }

    // 401 — Authentication errors
    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiResponse<Void>> handleAuthenticationException(AuthenticationException ex) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(ApiResponse.error("Invalid email or password"));
    }

    // 403 — Access denied
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiResponse<Void>> handleAccessDeniedException(AccessDeniedException ex) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
                .body(ApiResponse.error("Access denied"));
    }

    // 404 — Not found
    @ExceptionHandler(BookNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleBookNotFound(BookNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage()));
    }

    // 409 — Conflict
    @ExceptionHandler(EmailAlreadyExistsException.class)
    public ResponseEntity<ApiResponse<Void>> handleDuplicateEmail(EmailAlreadyExistsException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(ApiResponse.error(ex.getMessage()));
    }

    // 500 — All other exceptions
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleGenericException(Exception ex) {
        log.error("Unhandled exception", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("An unexpected error occurred. Please try again later."));
    }
}
```

Validation error response format:

```json
{
  "success": false,
  "message": "Validation failed",
  "data": {
    "title": "Title is required",
    "price": "Price must be greater than 0",
    "isbn": "Invalid ISBN-13 format"
  },
  "timestamp": "2025-05-06T10:30:00"
}
```

---

## 14. Security Best Practices

| Practice                                       | Why                                             |
| ---------------------------------------------- | ----------------------------------------------- |
| Always hash passwords with BCrypt              | Never store plain or MD5-hashed passwords       |
| Store JWT secret in environment variables      | Never commit secrets to Git                     |
| Set short JWT expiration (15 min–24 hours)     | Limits damage if a token is stolen              |
| Use HTTPS in production                        | Prevents token interception in transit          |
| Validate input with `@Valid` on every endpoint | Prevents injection attacks and bad data         |
| Return 401 (not 403) when unauthenticated      | 403 reveals that the resource exists            |
| Never expose stack traces to the client        | Leaks internal structure — log them server-side |
| Rate-limit `/auth/login`                       | Prevents brute-force attacks                    |

---

## 15. Knowledge Check

- [ ] I can add `@Valid` to a controller method and it validates the request body automatically
- [ ] I know the built-in validation annotations and when to use each
- [ ] I can create a custom constraint annotation and validator
- [ ] I understand what a JWT contains and how the signature verification works
- [ ] I can generate and validate JWTs using the JJWT library
- [ ] I understand what `SecurityFilterChain` does and can configure which URLs are public
- [ ] I understand the role of `JwtAuthenticationFilter` and where it sits in the request lifecycle
- [ ] I can restrict endpoints to specific roles using `hasRole()` or `@PreAuthorize`
- [ ] My `@RestControllerAdvice` catches all exception types and returns clean JSON errors
- [ ] I never store plain-text passwords and I never commit secrets to Git

---

## ✅ Phase 5 Complete

Your API is now secure. Users must register and log in to get a JWT, and only admins can modify books. In Phase 6 we write tests to prove all of this works, then deploy to the cloud.

**[→ Continue to Phase 6: Testing & Deployment](../phase-6-testing-deployment/README.md)**

---

_Phase 5 of 6 — Spring Boot Zero to Hero_
