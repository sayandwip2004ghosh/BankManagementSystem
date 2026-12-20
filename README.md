# SmartBank — Banking System

A simple Spring Boot banking application with JWT authentication and MySQL.

## Features

- Create account and login (JWT token)
- Balance enquiry and name enquiry
- Deposit, withdraw and transfer (transfers are transactional)
- Every credit, debit and transfer is saved as a transaction record

## Tech Stack

Java 17, Spring Boot 3, Spring Security, JWT, Spring Data JPA, MySQL 8, Maven, Swagger

## Run Locally

1. Create the database: `CREATE DATABASE bank;`
2. Set your MySQL password in `src/main/resources/application.properties`
3. From the folder that contains `pom.xml`, run:

```
mvnw clean spring-boot:run
```

4. Open http://localhost:8080/ and create an account, then log in.
5. API docs: http://localhost:8080/swagger-ui/index.html

## API Endpoints

| Method | URL | Auth | Description |
|---|---|---|---|
| POST | `/api/user` | No | Create account |
| POST | `/api/user/login` | No | Login, returns JWT |
| POST | `/api/user/balanceEnquiry` | JWT | Get balance |
| POST | `/api/user/nameEnquiry` | JWT | Get account name |
| POST | `/api/user/credit` | JWT | Deposit money |
| POST | `/api/user/debit` | JWT | Withdraw money |
| POST | `/api/user/transfer` | JWT | Transfer funds |

## Project Structure

- `controller` — REST endpoints
- `service` — business logic
- `repository` — database access (JPA)
- `entity` — database tables (`users`, `transactions`)
- `dto` — request and response objects
- `config` — security and JWT
- `exception` — global error handling
