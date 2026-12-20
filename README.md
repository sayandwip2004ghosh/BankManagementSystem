# 🏦 SmartBank – Banking Management System

A secure and simple **Banking Management System** developed using Java Spring Boot and MySQL. The application allows users to create accounts, authenticate using JWT, manage their bank balance, and perform secure financial transactions.

## ✨ Features

- **User Registration:** Create a new bank account.
- **User Login:** Secure authentication using JWT.
- **Balance Enquiry:** Check the current account balance.
- **Name Enquiry:** Retrieve account holder details.
- **Deposit Money:** Add money to the bank account.
- **Withdraw Money:** Withdraw money from the account.
- **Fund Transfer:** Transfer money between bank accounts.
- **Transaction History:** Store credit, debit, and transfer records.
- **Transactional Operations:** Ensure secure and consistent fund transfers.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Programming Language |
| Spring Boot 3 | Backend Framework |
| Spring Security | Application Security |
| JWT | Authentication |
| Spring Data JPA | Database Operations |
| Hibernate | ORM |
| MySQL 8 | Database |
| Maven | Dependency Management |
| Swagger / OpenAPI | API Documentation |

## 📂 Project Structure

```text
SmartBank/
│
├── src/main/java/
│   └── ...
│       ├── controller/   # REST API endpoints
│       ├── service/      # Business logic
│       ├── repository/   # Database operations
│       ├── entity/       # Database entities
│       ├── dto/          # Request and response objects
│       ├── config/       # Security and JWT configuration
│       └── exception/    # Exception handling
│
├── src/main/resources/
│   └── application.properties
│
├── pom.xml
└── mvnw
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SmartBank
```

### 2. Create MySQL Database

Open MySQL and execute:

```sql
CREATE DATABASE bank;
```

### 3. Configure Database

Update `src/main/resources/application.properties` with your MySQL credentials.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bank
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

Keep your actual database password and JWT secret private.

### 4. Run the Application

Open the terminal in the folder containing `pom.xml` and execute:

```bash
mvnw clean spring-boot:run
```

On Windows, you can also use:

```bash
mvnw.cmd clean spring-boot:run
```

### 5. Access the Application

- **Application:** http://localhost:8080/
- **Swagger API Documentation:** http://localhost:8080/swagger-ui/index.html

Create an account and log in to start using the banking services.

## 🔗 API Endpoints

| HTTP Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/user` | Public | Create a new account |
| POST | `/api/user/login` | Public | Login and generate JWT |
| POST | `/api/user/balanceEnquiry` | JWT Required | Check account balance |
| POST | `/api/user/nameEnquiry` | JWT Required | Get account holder name |
| POST | `/api/user/credit` | JWT Required | Deposit money |
| POST | `/api/user/debit` | JWT Required | Withdraw money |
| POST | `/api/user/transfer` | JWT Required | Transfer money |

## 🔐 Security

- JWT-based authentication.
- Spring Security for endpoint protection.
- Protected banking operations.
- Authentication required for financial transactions.

## 🎯 Project Objective

The main objective of SmartBank is to develop a secure and user-friendly banking application that simplifies basic banking operations and demonstrates backend development using Spring Boot, REST APIs, database integration, and JWT authentication.

## 👨‍💻 Author

sayandwip ghosh

Java | Spring Boot | MySQL | Backend Development
