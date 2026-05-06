# 🌱 Spring Boot Zero to Hero

> A self-paced, project-driven guide to building production-ready REST APIs with Spring Boot — from absolute zero to fully deployed.

---

## 📖 About This Series

This is a 6-phase learning series structured like a book. Each phase has its own `README.md` that you read, follow, and code along with. By the end, you will have built and deployed a complete, secure, tested REST API that you can show on your portfolio.

**No prior Spring experience needed.** Basic Java knowledge helps, and Phase 1 covers everything you need if you are new.

---

## 🗺️ Learning Map

| Phase                                              | Topic                 | Duration  | Difficulty      |
| -------------------------------------------------- | --------------------- | --------- | --------------- |
| [Phase 1](./phase-1-java-fundamentals/README.md)   | Java Fundamentals     | 1–2 weeks | 🟢 Beginner     |
| [Phase 2](./phase-2-spring-basics/README.md)       | Spring Boot Basics    | 3–5 days  | 🟢 Beginner     |
| [Phase 3](./phase-3-rest-api/README.md)            | Building REST APIs    | 1 week    | 🟡 Intermediate |
| [Phase 4](./phase-4-database-jpa/README.md)        | Database & JPA        | 1 week    | 🟡 Intermediate |
| [Phase 5](./phase-5-security-validation/README.md) | Security & Validation | 1–2 weeks | 🔴 Advanced     |
| [Phase 6](./phase-6-testing-deployment/README.md)  | Testing & Deployment  | 1 week    | 🔴 Advanced     |

**Total estimated time:** 6–10 weeks at your own pace.

---

## 🏗️ Repository Structure

```
spring-boot-zero-to-hero/
│
├── README.md                          ← You are here
│
├── phase-1-java-fundamentals/
│   ├── README.md                      ← Phase 1 book
│   └── exercises/                     ← Practice code
│
├── phase-2-spring-basics/
│   ├── README.md                      ← Phase 2 book
│   └── hello-spring/                  ← Starter project
│
├── phase-3-rest-api/
│   ├── README.md                      ← Phase 3 book
│   └── bookstore-api/                 ← REST API project
│
├── phase-4-database-jpa/
│   ├── README.md                      ← Phase 4 book
│   └── bookstore-api/                 ← Extended with DB
│
├── phase-5-security-validation/
│   ├── README.md                      ← Phase 5 book
│   └── bookstore-api/                 ← Extended with auth
│
└── phase-6-testing-deployment/
    ├── README.md                      ← Phase 6 book
    └── bookstore-api/                 ← Final production app
```

---

## 🎯 What You Will Build

Throughout this series you will build a **Bookstore REST API** — a real-world application that grows phase by phase:

- **Phase 3:** Basic CRUD endpoints for books
- **Phase 4:** Books stored in a PostgreSQL database
- **Phase 5:** User registration, JWT login, and protected routes
- **Phase 6:** Fully tested and deployed to the cloud with Docker

By Phase 6 your API will support:

- User registration and login with JWT
- Full CRUD for books, authors, and categories
- Role-based access control (ADMIN vs USER)
- Input validation with meaningful error messages
- Pagination and filtering
- Unit and integration tests
- Docker containerization
- Deployment to Railway or Render

---

## ⚙️ Prerequisites

Before starting, install:

- [JDK 17+](https://adoptium.net/) — the Java runtime
- [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download/) — best free IDE for Java
- [Maven](https://maven.apache.org/install.html) — dependency and build tool
- [Git](https://git-scm.com/) — version control
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — for Phase 6
- [Postman](https://www.postman.com/downloads/) — for testing your API endpoints

---

## 🧭 How to Use This Series

1. **Read first, code second.** Each phase README explains the concepts before you write a single line.
2. **Type the code yourself.** Do not copy-paste. The act of typing builds muscle memory.
3. **Break things.** When something does not work, that is the best learning opportunity.
4. **Commit often.** After each section, commit your code with a meaningful message.
5. **Ask questions.** Search the error, read the stack trace, understand the cause.

---

## 📚 Recommended Resources

| Resource                                                                                 | Type          | Use for    |
| ---------------------------------------------------------------------------------------- | ------------- | ---------- |
| [spring.io/guides](https://spring.io/guides)                                             | Official docs | Reference  |
| [Baeldung.com](https://www.baeldung.com)                                                 | Tutorials     | Deep dives |
| [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/) | Docs          | Everything |
| [Stack Overflow](https://stackoverflow.com/questions/tagged/spring-boot)                 | Community     | Debugging  |

---

## 🚀 Let's Start

Head to **[Phase 1 → Java Fundamentals](./phase-1-java-fundamentals/README.md)**

---

_Built for self-learners. No instructor needed. Just you, your terminal, and this guide._
