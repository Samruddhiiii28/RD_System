# FinTech – Digital Recurring Deposit (RD) System

A full-stack FinTech application concept for managing recurring deposit (RD) accounts, tracking installments and transactions, and providing customer assistance through an AI-powered support chatbot.

> **Project status:** This README combines the project description supplied by the developer with the backend configuration files currently available. The uploaded files confirm the Spring Boot/Gradle backend dependencies, but do not include the Java source code, React application, chatbot implementation, Docker configuration, or AWS deployment files. Update the implementation checklist below as each component is completed and verified.

## Overview

The Digital Recurring Deposit System is intended to provide customers with a digital platform to manage recurring deposits. The application is described as including a banking-style RD workflow and an AI-powered customer support chatbot.

### Goals

- Provide a digital interface for recurring deposit account management.
- Track RD installments and transaction history.
- Secure customer access using JWT-based authentication.
- Offer customer support through an AI-powered chatbot.
- Maintain conversation history and provide chatbot analytics.
- Support containerized deployment and hosting on AWS EC2.

## Main Features

The following features are part of the supplied project description. Their implementation should be verified against the source code before being presented as completed functionality.

### Recurring Deposit Platform

- Customer registration and login.
- RD account creation and management.
- Installment and transaction tracking.
- Transaction history.
- Secure authentication and authorization using JWT.

### AI Customer Support Chatbot

- Automated responses to customer queries.
- Conversation history tracking.
- Chatbot analytics dashboard.
- Chatbot training or knowledge-management module.

The project description reports that the chatbot automated **75% of customer queries across 100+ simulated users**. Include this metric in a portfolio or resume only if you can reproduce it using documented test data and a clearly defined calculation method. It is not independently verified by the configuration files supplied here.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Backend | Java 25 | Application development |
| Backend framework | Spring Boot 4.1.0 | Backend application framework |
| Web layer | Spring Web MVC | Web and REST endpoints |
| Persistence | Spring Data JPA | Database access and ORM integration |
| Database | PostgreSQL | Relational data storage |
| API documentation | Springdoc OpenAPI 2.8.9 | OpenAPI / Swagger documentation |
| Build tool | Gradle | Dependency and build management |
| Frontend | React.js | User interface, as described |
| Authentication | JWT | Token-based authentication, as described |
| Containerization | Docker | Container packaging, as described |
| Cloud | AWS EC2 | Hosting, as described |

**Configuration verified from `build.gradle`:** Java toolchain 25, Spring Boot Gradle plugin 4.1.0, Spring Dependency Management 1.1.7, Spring Data JPA, Spring Web MVC, Spring Web Services, PostgreSQL runtime driver, Springdoc OpenAPI 2.8.9, Spring Boot DevTools, and Spring Boot test dependencies.

React.js, JWT, Docker, AWS EC2 and the chatbot are taken from the supplied project description; their implementation is not confirmed by the uploaded backend configuration.

## Architecture (Conceptual)

```text
                 Customer
                    |
                    v
             React.js Frontend
                    |
               HTTP / REST
                    |
                    v
          Spring Boot Application
          /          |           \
         v           v            v
   RD Management  Authentication  Chatbot Service
         |         (JWT)              |
         v                            v
   Spring Data JPA               AI / Knowledge Base
         |
         v
     PostgreSQL

     Deployment target described:
       Docker -> AWS EC2
```

This is a high-level conceptual architecture based on the project description, not a verified source-code architecture.

## Backend Dependencies

The current `build.gradle` declares these main dependencies:

- `spring-boot-starter-data-jpa` – persistence and JPA integration.
- `spring-boot-starter-webmvc` – Spring MVC web application support.
- `spring-boot-starter-webservices` – Spring Web Services support.
- `org.postgresql:postgresql` – PostgreSQL JDBC driver.
- `springdoc-openapi-starter-webmvc-ui:2.8.9` – OpenAPI documentation UI.
- `spring-boot-devtools` – development-time tooling.

## Getting Started

### Prerequisites

Install the following before running the backend:

- JDK 25
- Git
- PostgreSQL
- A terminal (PowerShell, Command Prompt, or Bash)

The Gradle wrapper scripts are included in the supplied project files.

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd RD_System
```

Replace the placeholder with your actual GitHub repository URL.

### 2. Configure the database

Create a PostgreSQL database for the application. Then configure the database connection in the backend's Spring Boot configuration file, usually:

```text
src/main/resources/application.properties
```

Example configuration (replace the placeholders with your local values):

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/<DATABASE_NAME>
spring.datasource.username=<DATABASE_USERNAME>
spring.datasource.password=<DATABASE_PASSWORD>

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Do not commit real passwords, API keys, JWT secrets, or other credentials. Use environment variables or an untracked local configuration for secrets. Choose the schema-management setting appropriate for your development and production environments.

### 3. Run the backend

**Windows PowerShell:**

```powershell
.\gradlew.bat bootRun
```

**Linux / macOS:**

```bash
./gradlew bootRun
```

The default Spring Boot port is usually `8080`, unless the application configuration changes it.

### 4. Run tests

**Windows:**

```powershell
.\gradlew.bat test
```

**Linux / macOS:**

```bash
./gradlew test
```

### 5. Build the application

```bash
./gradlew build
```

On Windows, use:

```powershell
.\gradlew.bat build
```

## API Documentation

The project declares Springdoc OpenAPI UI support. After the application starts, try:

```text
http://localhost:8080/swagger-ui/index.html
```

The documentation page will be available only if the application starts successfully and its API documentation configuration is compatible with the installed dependencies.

## Security Considerations

For a financial application, security and correctness are essential:

- Hash passwords using a secure password encoder; never store plain-text passwords.
- Validate and authorize every protected API request.
- Enforce role-based access for customer and administrator operations.
- Keep JWT signing secrets outside source control.
- Use `BigDecimal` for monetary calculations rather than floating-point types.
- Use database transactions for operations that must succeed or fail together.
- Validate transaction ownership so one customer cannot access another customer's records.
- Use HTTPS in deployed environments.
- Never expose real banking credentials or sensitive customer information in logs.

This project should use simulated transactions unless it has been explicitly integrated with an authorized banking or payment provider. It should not be represented as a live banking service without the required integrations, security controls and compliance review.

## Repository Structure

The uploaded files confirm a Gradle-based Java project named `RD_System`. The complete source tree was not included in the files supplied for this README, so the structure below is a suggested layout rather than a verified listing.

```text
RD_System/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── <application-package>/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── entity/
│   │   │       ├── dto/
│   │   │       ├── config/
│   │   │       └── security/
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
├── .gitignore
└── README.md
```

If the React frontend is maintained in a separate folder or repository, document its actual location and its setup commands here.

## Implementation Checklist

Update this checklist to reflect the actual state of the application:

- [ ] RD account creation and management
- [ ] Installment tracking
- [ ] Transaction history
- [ ] JWT authentication and authorization
- [ ] Customer and administrator roles
- [ ] AI customer support chatbot
- [ ] Conversation history
- [ ] Chatbot analytics dashboard
- [ ] Chatbot training / knowledge management
- [ ] React.js frontend integration
- [ ] PostgreSQL integration tested
- [ ] Automated tests
- [ ] Docker image and container tested
- [ ] AWS EC2 deployment verified
- [ ] API documentation verified

## Future Enhancements

- Add comprehensive validation and exception handling.
- Add audit logs for important account and transaction operations.
- Add scheduled installment reminders.
- Add robust test coverage for RD and maturity calculations.
- Improve chatbot response evaluation and fallback handling.
- Add monitoring, centralized logs and deployment automation.

## Disclaimer

This is an educational software project and should use simulated financial data and transactions unless appropriate regulated integrations and safeguards are in place. It is not a substitute for an actual bank's recurring deposit service.

## Author

**Samruddhi Gaikwad**

FinTech | Java | Spring Boot | React.js | PostgreSQL
