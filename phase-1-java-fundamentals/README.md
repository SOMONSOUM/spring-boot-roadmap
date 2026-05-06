# Phase 1 — Java Fundamentals

> **Goal:** Build the Java foundation you need before touching Spring Boot. If you already know Java well, skim this and move to Phase 2.

---

## 📋 Table of Contents

1. [Why Java?](#1-why-java)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [Java Basics Refresher](#3-java-basics-refresher)
4. [Object-Oriented Programming](#4-object-oriented-programming)
5. [Collections Framework](#5-collections-framework)
6. [Generics](#6-generics)
7. [Exception Handling](#7-exception-handling)
8. [Functional Interfaces & Lambdas](#8-functional-interfaces--lambdas)
9. [Maven — Your Build Tool](#9-maven--your-build-tool)
10. [Practice Exercises](#10-practice-exercises)
11. [Knowledge Check](#11-knowledge-check)

---

## 1. Why Java?

Java has been one of the most widely used programming languages for backend development for over 25 years. Spring Boot — the framework you are about to learn — is built on Java, and understanding Java well means you will understand _why_ Spring Boot works the way it does, not just _how_ to use it.

**Key traits of Java you will rely on in Spring Boot:**

- Strongly typed — every variable has a declared type, which catches bugs at compile time
- Object-oriented — everything is a class or an instance of a class
- Platform-independent — compiled bytecode runs on any JVM
- Huge ecosystem — Maven Central hosts millions of libraries

---

## 2. Setting Up Your Environment

### Install JDK 17

Spring Boot 3.x requires Java 17 or higher. Download from [Adoptium](https://adoptium.net/).

Verify your installation:

```bash
java -version
# Expected output:
# openjdk version "17.x.x" ...

javac -version
# Expected output:
# javac 17.x.x
```

### Install IntelliJ IDEA

Download [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) — it is free and the best IDE for Spring Boot development.

After installing, open IntelliJ → New Project → Java → select JDK 17.

### Install Maven

Maven manages your project dependencies (like npm for Node.js, pip for Python).

```bash
# macOS (Homebrew)
brew install maven

# Ubuntu / Debian
sudo apt install maven

# Windows — download from https://maven.apache.org/install.html
# Then add to PATH

# Verify
mvn -version
```

### Install Git

```bash
# macOS
brew install git

# Ubuntu
sudo apt install git

# Verify
git --version
```

Configure Git with your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## 3. Java Basics Refresher

### Variables and Data Types

```java
// Primitive types
int age = 25;
long population = 7_800_000_000L;
double price = 19.99;
boolean isActive = true;
char grade = 'A';

// Reference types
String name = "Alice";
String greeting = "Hello, " + name; // String concatenation

// Type inference with var (Java 10+)
var city = "Phnom Penh"; // Compiler infers type as String
```

### Strings

Strings are immutable in Java — once created, they cannot be changed.

```java
String s = "Spring Boot";

// Common methods
s.length();           // 11
s.toUpperCase();      // "SPRING BOOT"
s.toLowerCase();      // "spring boot"
s.contains("Boot");   // true
s.replace("Boot", "Framework"); // "Spring Framework"
s.trim();             // removes leading/trailing whitespace
s.split(" ");         // ["Spring", "Boot"]
s.startsWith("Sp");  // true

// String.format (preferred over concatenation in complex cases)
String msg = String.format("Hello, %s! You are %d years old.", "Alice", 30);

// StringBuilder for building strings efficiently in loops
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++) {
    sb.append("item").append(i).append(", ");
}
String result = sb.toString();
```

### Control Flow

```java
// if / else if / else
int score = 85;
if (score >= 90) {
    System.out.println("A");
} else if (score >= 80) {
    System.out.println("B");
} else {
    System.out.println("C");
}

// switch expression (Java 14+)
String day = "MONDAY";
String type = switch (day) {
    case "MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY" -> "Weekday";
    case "SATURDAY", "SUNDAY" -> "Weekend";
    default -> "Unknown";
};

// for loop
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}

// enhanced for loop (for-each)
int[] numbers = {1, 2, 3, 4, 5};
for (int n : numbers) {
    System.out.println(n);
}

// while loop
int count = 0;
while (count < 5) {
    count++;
}
```

### Methods

```java
public class Calculator {

    // A method that takes two ints and returns their sum
    public int add(int a, int b) {
        return a + b;
    }

    // A void method — performs an action, returns nothing
    public void printResult(int result) {
        System.out.println("Result: " + result);
    }

    // Static method — called on the class, not an instance
    public static double square(double n) {
        return n * n;
    }
}
```

---

## 4. Object-Oriented Programming

OOP is the foundation of Spring Boot. Spring manages _objects_ (called Beans), injects _dependencies_ between them, and relies heavily on _interfaces_ and _inheritance_ to allow flexible, modular code.

### Classes and Objects

```java
// A class is a blueprint
public class Book {

    // Fields (state)
    private String title;
    private String author;
    private double price;

    // Constructor
    public Book(String title, String author, double price) {
        this.title = title;
        this.author = author;
        this.price = price;
    }

    // Getters (access private fields)
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public double getPrice() { return price; }

    // Setters (modify private fields)
    public void setPrice(double price) {
        if (price < 0) throw new IllegalArgumentException("Price cannot be negative");
        this.price = price;
    }

    // Behaviour
    public String getSummary() {
        return String.format("'%s' by %s — $%.2f", title, author, price);
    }

    // Override toString for readable output
    @Override
    public String toString() {
        return getSummary();
    }
}

// Creating and using objects
Book book = new Book("Clean Code", "Robert Martin", 35.99);
System.out.println(book.getTitle());  // "Clean Code"
System.out.println(book);            // 'Clean Code' by Robert Martin — $35.99
```

### Interfaces

Interfaces define a **contract** — what a class _can do_ without specifying _how_ it does it. Spring Boot uses interfaces everywhere (e.g. `JpaRepository`, `UserDetailsService`).

```java
// Define the contract
public interface Printable {
    void print();                        // abstract method — must be implemented
    default String getFormat() {         // default method — optional to override
        return "text/plain";
    }
}

// Implement the contract
public class Invoice implements Printable {
    private String content;

    public Invoice(String content) {
        this.content = content;
    }

    @Override
    public void print() {
        System.out.println("Invoice: " + content);
    }
}

// Use the interface type (program to the interface, not the implementation)
Printable doc = new Invoice("Order #1234 — $99.00");
doc.print();
```

### Inheritance

```java
// Parent class
public class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public String speak() {
        return "...";
    }
}

// Child class extends parent
public class Dog extends Animal {

    public Dog(String name) {
        super(name); // call parent constructor
    }

    @Override
    public String speak() {
        return "Woof!";
    }

    public void fetch() {
        System.out.println(name + " fetches the ball!");
    }
}

Dog dog = new Dog("Rex");
System.out.println(dog.speak());  // "Woof!"
dog.fetch();                      // "Rex fetches the ball!"
```

### Abstract Classes

Abstract classes sit between interfaces and concrete classes — they can have both abstract methods and implemented methods.

```java
public abstract class Shape {
    protected String color;

    public Shape(String color) {
        this.color = color;
    }

    // Subclasses must implement this
    public abstract double area();

    // Shared implementation
    public void describe() {
        System.out.printf("A %s shape with area %.2f%n", color, area());
    }
}

public class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}
```

---

## 5. Collections Framework

Spring Boot constantly returns lists, maps, and sets from its repositories and services. You must be comfortable with these.

### List

```java
import java.util.ArrayList;
import java.util.List;

List<String> fruits = new ArrayList<>();
fruits.add("Mango");
fruits.add("Banana");
fruits.add("Apple");

fruits.size();          // 3
fruits.get(0);          // "Mango"
fruits.contains("Banana"); // true
fruits.remove("Banana");
fruits.set(0, "Papaya"); // replace

// Iterate
for (String fruit : fruits) {
    System.out.println(fruit);
}

// List.of — creates an immutable list (useful for test data)
List<String> days = List.of("Monday", "Tuesday", "Wednesday");
```

### Map

```java
import java.util.HashMap;
import java.util.Map;

Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 87);
scores.put("Charlie", 92);

scores.get("Alice");          // 95
scores.containsKey("Bob");    // true
scores.getOrDefault("Dave", 0); // 0

// Iterate over entries
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

### Set

```java
import java.util.HashSet;
import java.util.Set;

Set<String> roles = new HashSet<>();
roles.add("USER");
roles.add("ADMIN");
roles.add("USER"); // duplicate — ignored

roles.size();          // 2
roles.contains("ADMIN"); // true
```

---

## 6. Generics

Generics allow you to write type-safe reusable code. Spring Boot's `ResponseEntity<T>`, `Optional<T>`, `List<T>`, and `Page<T>` all use generics.

```java
// A generic class — T is a type parameter
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;      // T can be any type

    public ApiResponse(boolean success, String message, T data) {
        this.success = success;
        this.message = message;
        this.data = data;
    }

    public T getData() { return data; }
    public boolean isSuccess() { return success; }
}

// Use with a String
ApiResponse<String> stringResponse = new ApiResponse<>(true, "OK", "Hello");

// Use with a Book object
ApiResponse<Book> bookResponse = new ApiResponse<>(true, "Found", new Book("Clean Code", "Martin", 35.99));
```

### Optional

`Optional<T>` prevents `NullPointerException` by wrapping a value that may or may not exist. Spring Data JPA returns `Optional` from `findById()`.

```java
import java.util.Optional;

Optional<String> name = Optional.of("Alice");
Optional<String> empty = Optional.empty();

name.isPresent();        // true
name.get();              // "Alice"
empty.isPresent();       // false

// The safe way to handle Optional
name.ifPresent(n -> System.out.println("Hello, " + n));

String result = empty.orElse("Default");       // "Default"
String computed = empty.orElseGet(() -> "Computed"); // "Computed"

// Throw if absent
String value = name.orElseThrow(() -> new RuntimeException("Not found"));
```

---

## 7. Exception Handling

Understanding exceptions is critical for building robust APIs. Spring Boot lets you handle exceptions globally (covered in Phase 5), but you must understand how they work first.

```java
// Checked vs unchecked exceptions
// Checked: must be declared or caught (e.g. IOException)
// Unchecked (RuntimeException): no forced handling (e.g. NullPointerException)

// try-catch-finally
try {
    int result = 10 / 0; // throws ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero: " + e.getMessage());
} finally {
    System.out.println("This always runs");
}

// try-with-resources (auto-closes resources)
try (var reader = new java.io.FileReader("file.txt")) {
    // use reader
} catch (java.io.IOException e) {
    e.printStackTrace();
}

// Custom exception
public class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(Long id) {
        super("Book with id " + id + " not found");
    }
}

// Throw it
public Book findBook(Long id) {
    return bookRepository.findById(id)
        .orElseThrow(() -> new BookNotFoundException(id));
}
```

---

## 8. Functional Interfaces & Lambdas

Spring Boot uses lambdas extensively. The Spring Security configuration and Stream API both rely on functional programming.

### Lambda Basics

```java
// Old way — anonymous class
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running!");
    }
};

// Lambda way
Runnable r2 = () -> System.out.println("Running!");

// With parameters
java.util.function.Function<String, Integer> length = s -> s.length();
System.out.println(length.apply("Hello")); // 5

// Predicate — returns boolean
java.util.function.Predicate<Integer> isPositive = n -> n > 0;
System.out.println(isPositive.test(5));   // true
System.out.println(isPositive.test(-3));  // false
```

### Stream API

Streams allow you to process collections in a declarative, functional style.

```java
import java.util.List;
import java.util.stream.Collectors;

List<String> names = List.of("Alice", "Bob", "Anna", "Charlie", "Amy");

// Filter names starting with "A", sort them, collect to a new list
List<String> result = names.stream()
    .filter(name -> name.startsWith("A"))
    .sorted()
    .collect(Collectors.toList());
// result: ["Alice", "Amy", "Anna"]

// Map — transform each element
List<Integer> nameLengths = names.stream()
    .map(String::length)
    .collect(Collectors.toList());
// result: [5, 3, 4, 7, 3]

// Reduce — aggregate
int totalLength = names.stream()
    .mapToInt(String::length)
    .sum(); // 22

// findFirst with Optional
Optional<String> first = names.stream()
    .filter(n -> n.startsWith("C"))
    .findFirst();
first.ifPresent(System.out::println); // "Charlie"
```

---

## 9. Maven — Your Build Tool

Maven manages your project's dependencies, builds, and lifecycle. Every Spring Boot project is a Maven project.

### Project Structure

```
my-project/
├── pom.xml              ← Project descriptor (all dependencies go here)
└── src/
    ├── main/
    │   ├── java/        ← Your source code
    │   └── resources/   ← Config files (application.properties)
    └── test/
        └── java/        ← Your test code
```

### The `pom.xml` File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <!-- Your project identity -->
    <groupId>com.yourname</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0</version>

    <!-- Dependencies — Maven downloads these automatically -->
    <dependencies>

        <!-- Example: add the Gson library for JSON -->
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.10.1</version>
        </dependency>

    </dependencies>
</project>
```

### Common Maven Commands

```bash
# Download all dependencies
mvn dependency:resolve

# Compile source code
mvn compile

# Run all tests
mvn test

# Package into a JAR file
mvn package

# Clean build output
mvn clean

# Clean + build + test in one go
mvn clean install
```

---

## 10. Practice Exercises

Create a folder called `exercises/` and build these programs. Each one uses concepts from this phase.

### Exercise 1 — Library System

Create a `Book` class with fields: `id`, `title`, `author`, `isbn`, `price`, `isAvailable`.

- Add a constructor, getters/setters, `toString()`
- Create a `Library` class with a `List<Book>` field
- Add methods: `addBook(Book)`, `removeBook(String isbn)`, `findByAuthor(String)`, `getAllAvailableBooks()`
- Use streams in your search methods

### Exercise 2 — Generic Stack

Implement a generic `Stack<T>` class with:

- `push(T item)` — add to top
- `pop()` — remove and return top, throw exception if empty
- `peek()` — return top without removing
- `isEmpty()` — return true if no elements
- `size()` — return number of elements

### Exercise 3 — Student Grade Calculator

- Create a `Student` class with `name` and a `Map<String, Integer>` of subject → score
- Add a method `getAverage()` using streams
- Add `getGrade()` that returns "A", "B", "C", "D", or "F"
- Create a list of 5 students and print: the top scorer, average class score, all students with grade A

### Exercise 4 — Custom Exception

- Create a `InsufficientFundsException` (extends `RuntimeException`)
- Create a `BankAccount` class with `balance`, `deposit(double)`, `withdraw(double)` (throws if balance insufficient)
- Write a main method that handles the exception gracefully and prints a friendly message

---

## 11. Knowledge Check

Before moving to Phase 2, make sure you can answer yes to all of these:

- [ ] I can create a class with private fields, a constructor, and getters/setters
- [ ] I understand the difference between an interface and an abstract class
- [ ] I can create and use a `List`, `Map`, and `Set`
- [ ] I know what `Optional<T>` is and why it exists
- [ ] I can write a lambda expression and use it with `filter()`, `map()`, and `collect()` on a stream
- [ ] I understand what Maven is and what `pom.xml` does
- [ ] I can create a custom exception and throw it from a method
- [ ] I can run `mvn clean install` and understand what it does

---

## ✅ Phase 1 Complete

You now have the Java foundation needed for Spring Boot. In Phase 2, you will generate your first Spring Boot project, understand how Spring manages objects, and run your first web application.

**[→ Continue to Phase 2: Spring Boot Basics](../phase-2-spring-basics/README.md)**

---

_Phase 1 of 6 — Spring Boot Zero to Hero_
