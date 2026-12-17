# Mini Mercari — Spring Boot and MySQL Marketplace Backend (Mercari Clone in Progress)

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0-green) ![MySQL](https://img.shields.io/badge/MySQL-JPA-blue) ![Maven](https://img.shields.io/badge/Build-Maven-red)

**Mini Mercari** is a learning project that recreates the core idea of the Mercari marketplace — users registering to buy and sell items — using a **Java 21, Spring Boot and MySQL** backend with Spring Data JPA. The current code implements the first building block: user registration through a REST API. A React frontend is planned but is not included in this repository yet.

## What is Mini Mercari?

Mini Mercari is an in-progress clone of a C2C marketplace like Mercari, built to practise full-stack development. Right now it is a Spring Boot REST backend with one working endpoint, `POST /api/users`, which registers a user (full name, email, password, phone number, address) into a MySQL database with role `USER` and status `ACTIVE`.

> **Project summary:** Mini Mercari, by Thushan Rathnayaka, a Sri Lankan software student in Japan. Technology: Java 21, Spring Boot 4.1.0, Spring Web MVC, Spring Data JPA, MySQL, Lombok, Maven. Purpose: learn marketplace backend development by cloning Mercari-style user registration first, then listings and orders. Status: early development — backend user registration only; no frontend, product, order or payment code in this repository yet.

## Features

- **User registration API** — `POST /api/users` in `UserController`, accepting a `UserDTO` JSON body.
- **Layered architecture** — controller → `UserService` / `UserServiceImpl` → `UserRepository` (Spring Data JPA) → `User` entity.
- **User entity** — auto-generated ID, unique non-null email, full name, password, phone number, address, role and status; new users saved with role `USER`, status `ACTIVE`.
- **Automatic schema update** — Hibernate `ddl-auto: update`; JDBC URL creates `mini_mercari_db` if missing.
- **Context-load test** — `MiniMercariApplicationTests`.

Planned, not yet in this repository: React frontend, product listings, image upload, orders, payments, login/authentication and password hashing. Note: passwords are currently stored as received, without hashing — do not use real passwords with this build.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 (Spring Web MVC, Spring Data JPA, Validation) |
| Database | MySQL (`mini_mercari_db`), MySQL Connector/J |
| ORM | Hibernate via Spring Data JPA |
| Boilerplate | Lombok |
| Build | Maven (wrapper included: `backend/mvnw`) |
| Frontend | React planned — not present yet |

## Architecture

```mermaid
flowchart LR
    Client[API client or future React frontend] -->|POST api users| UC[UserController]
    UC --> US[UserServiceImpl]
    US --> UR[UserRepository JpaRepository]
    UR --> UE[User entity]
    UE --> DB[(MySQL mini_mercari_db)]
    UC -.-> DTO[UserDTO request body]
```

## Project Structure

```text
mini-mercari/
└── backend/
    ├── pom.xml
    ├── mvnw / mvnw.cmd
    └── src/
        ├── main/
        │   ├── java/com/thushan/mini_mercari/
        │   │   ├── MiniMercariApplication.java
        │   │   ├── controller/UserController.java
        │   │   ├── dto/UserDTO.java
        │   │   ├── entity/User.java
        │   │   ├── repository/UserRepository.java
        │   │   └── service/
        │   └── resources/application.yaml
        └── test/java/com/thushan/mini_mercari/
            └── MiniMercariApplicationTests.java
```

## How to Run

Prerequisites: JDK 21 and MySQL Server running locally.

1. Set your own MySQL username and password in `backend/src/main/resources/application.yaml` (do not commit real credentials).
2. Start the backend: `cd backend` then `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
3. Register a user: `curl -X POST http://localhost:8080/api/users -H "Content-Type: application/json" -d '{"fullName":"Test User","email":"test@example.com","password":"change-me","phoneNumber":"09000000000","address":"Tokyo, Japan"}'`

Expected response: `User Saved Successfully`.

## FAQ

### Is Mini Mercari a full Mercari clone?
Not yet. Only the Spring Boot backend with user registration. Listings, orders and the React frontend are planned next steps.

### What database does Mini Mercari use?
MySQL, local `mini_mercari_db`, created automatically if missing.

### Is user registration secure?
Not production-ready: no authentication and passwords are not hashed yet. Learning project only.

## Author

**Thushan Rathnayaka** — Sri Lankan software student in Japan.
- GitHub: https://github.com/tt25304025-dev
- Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
