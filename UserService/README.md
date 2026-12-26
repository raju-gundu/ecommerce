# UserService

Authentication, user management, and OAuth2/OIDC Authorization Server microservice for the eCommerce platform. Built with Spring Boot 3.3.1, Java 17, MySQL, Flyway, Spring Security / Authorization Server, and Spring Kafka, and containerized with Docker and Docker Compose.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Architecture Overview](#architecture-overview)
- [Running with Docker (Recommended)](#running-with-docker-recommended)
- [Running Locally (Without Docker)](#running-locally-without-docker)
- [Configuration & Environment Variables](#configuration--environment-variables)
- [Database Schema & Migrations](#database-schema--migrations)
- [REST API Reference](#rest-api-reference)
- [OAuth2 / OIDC Authorization Server](#oauth2--oidc-authorization-server)
- [Kafka Integration](#kafka-integration)
- [Testing](#testing)
- [Known Issues & Caveats](#known-issues--caveats)

---

## Features

- **User Management**: Signup with BCrypt password hashing, login with opaque token generation (30-day expiry), soft-delete logout, and token validation.
- **Role-Based Model**: Users linked to roles via a many-to-many relationship (`user_roles`).
- **OAuth2 Authorization Server & OIDC 1.0**: Backed by JPA entities and repositories for clients, authorizations, and consents.
- **JWT Customization**: Adds `roles` (with any `ROLE_` prefix stripped) and `userId` claims to issued OAuth2 access tokens.
- **Database Migrations**: Versioned MySQL schema management with Flyway and Hibernate schema validation (`ddl-auto=validate`).
- **Event Publishing**: Publishes email event payloads to the `sendEmail` Kafka topic on user signup.
- **Containerized Stack**: Multi-stage non-root Alpine Docker image orchestrated with MySQL 9.6 and phpMyAdmin via Docker Compose.

---

## Tech Stack

| Category | Technology | Version |
| --- | --- | --- |
| Language | Java | 17 |
| Framework | Spring Boot | 3.3.1 |
| Build Tool | Maven (with wrapper `mvnw` / `mvnw.cmd`) | 3.9 (Docker build stage) |
| Web | Spring Web (`spring-boot-starter-web`) | 3.3.1 (managed) |
| Persistence | Spring Data JPA + MySQL Connector/J | 3.3.1 (managed) |
| Database | MySQL | 9.6 (Docker Compose) |
| DB Admin UI | phpMyAdmin | `phpmyadmin/phpmyadmin` |
| Migrations | Flyway (`flyway-core`, `flyway-mysql`) | 10.15.0 |
| Security & Auth | Spring Security & OAuth2 Authorization Server | 3.3.1 (managed) |
| Messaging | Spring Kafka (`spring-kafka`) | 3.2.2 |
| Utilities | Apache Commons Lang3, Lombok | 3.14.0 / managed |

---

## Project Structure

```text
UserService/
├── Dockerfile                          # Multi-stage Maven build + non-root JRE runtime
├── docker-compose.yml                  # MySQL 9.6, phpMyAdmin, and user-service stack
├── .dockerignore
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/ecommerce/userservice/
    │   │   ├── UserServiceApplication.java
    │   │   ├── configs/
    │   │   │   ├── Configurations.java             # BCryptPasswordEncoder bean
    │   │   │   └── SecurityConfigurations.java     # Permit-all SecurityFilterChain
    │   │   ├── controlleradvices/
    │   │   │   └── ExceptionHandlers.java          # Maps UserNotFoundException -> 404
    │   │   ├── controllers/
    │   │   │   ├── UserController.java             # /users/* endpoints
    │   │   │   └── HelloController.java            # /hello/say/{name}/{times}
    │   │   ├── dtos/
    │   │   │   ├── SignUpRequestDTO.java
    │   │   │   ├── LoginRequestDTO.java
    │   │   │   ├── LogoutRequestDTO.java
    │   │   │   ├── UserDto.java
    │   │   │   ├── SendEmailEventDto.java
    │   │   │   └── ExceptionDTO.java
    │   │   ├── exceptions/
    │   │   │   └── UserNotFoundException.java
    │   │   ├── models/
    │   │   │   ├── BaseModel.java                  # id, createdAt, updatedAt, deleted
    │   │   │   ├── User.java
    │   │   │   ├── Role.java
    │   │   │   └── Token.java
    │   │   ├── repositories/
    │   │   │   ├── UserRepository.java
    │   │   │   └── TokenRepository.java
    │   │   ├── security/
    │   │   │   ├── SecurityConfig.java             # OAuth2 Auth Server, OIDC, JWK, JWT claims
    │   │   │   ├── models/
    │   │   │   │   ├── Authorization.java
    │   │   │   │   ├── AuthorizationConsent.java
    │   │   │   │   ├── Client.java
    │   │   │   │   ├── CusomUserDetails.java
    │   │   │   │   └── CustomGrantedAuthority.java
    │   │   │   ├── repositories/
    │   │   │   │   ├── AuthorizationRepository.java
    │   │   │   │   ├── AuthorizationConsentRepository.java
    │   │   │   │   ├── ClientRepository.java
    │   │   │   │   └── JpaRegisteredClientRepository.java
    │   │   │   └── services/
    │   │   │       ├── CustomerDetailsService.java
    │   │   │       ├── JpaOAuth2AuthorizationService.java
    │   │   │       └── JpaOAuth2AuthorizationConsentService.java
    │   │   └── services/
    │   │       ├── UserServiceInterface.java
    │   │       └── UserService.java
    │   └── resources/
    │       ├── application.properties
    │       └── db/migration/
    │           ├── V1__.sql
    │           └── V2__authorization_server_jpa.sql
    └── test/java/com/ecommerce/userservice/
        └── UserServiceApplicationTests.java
```

---

## Architecture Overview

```mermaid
flowchart LR
    Client["Client / Other Microservices"] -->|HTTP :8181| App["user-service<br/>(Spring Boot + OAuth2 Auth Server)"]
    App -->|JDBC :3306| DB[("MySQL 9.6<br/>(user_service_mysql)")]
    App -.->|"Topic: sendEmail<br/>(external broker required)"| Kafka["Kafka Broker"]
    Admin["Developer"] -->|HTTP :8484| PMA["phpMyAdmin<br/>(user_service_phpmyadmin)"]
    PMA --> DB
```

---

## Running with Docker (Recommended)

### Prerequisites

- Docker Desktop (or Docker Engine with Docker Compose v2)

### 1. Create a `.env` file

Create a `.env` file in the repository root (the file is already excluded by `.dockerignore`):

```env
MYSQL_ROOT_PASSWORD=rootpassword
USER_SERVICE_DB_NAME=userservice
USER_SERVICE_DB_USER=user_svc
USER_SERVICE_DB_PASSWORD=user_svc_password
DB_PORT=3306
```

> **Tip:** Consider adding `.env` to `.gitignore` before committing changes so secrets are never pushed to Git.

### 2. Build and start the stack

```bash
docker compose up --build -d
```

Docker Compose starts three containers on the `mysql` bridge network:

| Service | Container Name | Host Port | Container Port | Notes |
| --- | --- | --- | --- | --- |
| `user-service` | `user_service` | `8181` | `8181` | Built from `Dockerfile`; waits for healthy `mysql` |
| `mysql` | `user_service_mysql` | `3306` | `3306` | `mysql:9.6` with persistent volume `mysql_data` |
| `phpmyadmin` | `user_service_phpmyadmin` | `8484` | `80` | Connects to `mysql:3306`; waits for healthy `mysql` |

### 3. Verify & manage containers

```bash
# Check container status and health
docker compose ps

# Follow user-service logs
docker compose logs -f user-service

# Smoke test
curl http://localhost:8181/hello/say/World/2
```

### 4. Stopping the application

```bash
# Stop only user-service (keeps MySQL and phpMyAdmin running, frees port 8181)
docker compose stop user-service

# Start it back up later
docker compose start user-service

# Stop all containers without removing them
docker compose stop

# Stop and remove all containers (keeps MySQL data volume)
docker compose down

# Stop and remove all containers AND wipe MySQL data volume
docker compose down -v
```

### Dockerfile Details

- **Build stage**: `maven:3.9-eclipse-temurin-17-alpine` — resolves dependencies offline with `mvn dependency:go-offline -B`, then packages with `mvn clean package -DskipTests -B`.
- **Runtime stage**: `eclipse-temurin:17-jre-alpine` — runs as a non-root user (`appuser` in `appgroup`), exposes port `8181`, and configures container-aware JVM memory:
  ```text
  java -XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -jar app.jar
  ```

---

## Running Locally (Without Docker)

### Prerequisites

- Java 17+
- Running MySQL instance (with the target database created)
- Optional: Kafka broker reachable at `localhost:9092` (required when calling `POST /users/signup`)

### Environment setup & run

Set the required environment variables and start the app using the Maven wrapper:

**PowerShell (Windows):**
```powershell
$env:DB_HOST="localhost"
$env:DB_PORT="3306"
$env:USER_SERVICE_DB_NAME="userservice"
$env:USER_SERVICE_DB_USER="user_svc"
$env:USER_SERVICE_DB_PASSWORD="user_svc_password"
.\mvnw.cmd spring-boot:run
```

**Bash (Linux/macOS):**
```bash
export DB_HOST=localhost
export DB_PORT=3306
export USER_SERVICE_DB_NAME=userservice
export USER_SERVICE_DB_USER=user_svc
export USER_SERVICE_DB_PASSWORD=user_svc_password
./mvnw spring-boot:run
```

The service listens on `http://localhost:8181`.

### Stopping the local application

- Press `Ctrl + C` in the terminal running `spring-boot:run`.
- If port `8181` is still in use:
  - **PowerShell (Windows):**
    ```powershell
    Get-NetTCPConnection -LocalPort 8181 | Select-Object -ExpandProperty OwningProcess
    Stop-Process -Id <PID> -Force
    ```
  - **Bash (Linux/macOS):**
    ```bash
    lsof -i :8181
    kill -9 <PID>
    ```

---

## Configuration & Environment Variables

Configured in `src/main/resources/application.properties`:

| Variable | Used In | Description |
| --- | --- | --- |
| `DB_HOST` | `spring.datasource.url` | MySQL host (set to `mysql` automatically by `docker-compose.yml`) |
| `DB_PORT` | `spring.datasource.url` | MySQL port (e.g. `3306`) |
| `USER_SERVICE_DB_NAME` | `spring.datasource.url`, `MYSQL_DATABASE` | Target MySQL database name |
| `USER_SERVICE_DB_USER` | `spring.datasource.username`, `MYSQL_USER` | MySQL application username |
| `USER_SERVICE_DB_PASSWORD` | `spring.datasource.password`, `MYSQL_PASSWORD` | MySQL application password |
| `MYSQL_ROOT_PASSWORD` | `docker-compose.yml` (`mysql`, `phpmyadmin`) | MySQL root password for container initialization and phpMyAdmin |

Key application properties:

```properties
spring.application.name=UserService
spring.jpa.hibernate.ddl-auto=validate
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.show-sql=true
server.port=8181
logging.level.org.springframework.security.*=TRACE
```

---

## Database Schema & Migrations

Flyway runs automatically at startup using scripts in `src/main/resources/db/migration/`:

- **`V1__.sql`** — Core user and token tables:
  - `role` (`id`, `created_at`, `updated_at`, `deleted`, `name`)
  - `user` (`id`, `created_at`, `updated_at`, `deleted`, `name`, `email`, `hashed_password`, `is_email_verified`)
  - `token` (`id`, `created_at`, `updated_at`, `deleted`, `token`, `user_id` FK -> `user.id`, `expiry_at`)
  - `user_roles` (`user_id` FK -> `user.id`, `roles_id` FK -> `role.id`)
- **`V2__authorization_server_jpa.sql`** — Spring Authorization Server persistence tables:
  - `authorization` (codes, access/refresh/OIDC ID/user/device tokens and metadata)
  - `authorization_consent` (composite PK: `registered_client_id`, `principal_name`; `authorities`)
  - `client` (registered OAuth2 clients, auth methods, grant types, redirect URIs, scopes, client/token settings)

---

## REST API Reference

Base URL: `http://localhost:8181`

### `POST /users/signup`

Creates a new user with a BCrypt-hashed password and publishes a `SendEmailEventDto` JSON message to the Kafka topic `sendEmail`.

- **Request body** (`SignUpRequestDTO`):
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "password": "secret"
  }
  ```
- **Response** (`200 OK`, `UserDto`):
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "roles": null,
    "emailVerified": false
  }
  ```

### `POST /users/login`

Validates credentials against the stored BCrypt hash, creates a 128-character alphanumeric opaque `Token` valid for 30 days, and persists it in the `token` table.

- **Request body** (`LoginRequestDTO`):
  ```json
  {
    "email": "jane@example.com",
    "password": "secret"
  }
  ```
- **Success response** (`200 OK`): Returns the saved `Token` entity (including `id`, `token`, `expiryAt`, `deleted`, `createdAt`, `updatedAt`, and nested `user`).
- **Error response** (`404 Not Found`, `ExceptionDTO`): Returned when email is not found or password does not match:
  ```json
  {
    "details": "Something went wrong",
    "message": "Please enter valid email"
  }
  ```

### `POST /users/logout`

Soft-deletes (`deleted = true`) the matching active token if found. Always returns `200 OK` with an empty body.

- **Request body** (`LogoutRequestDTO`):
  ```json
  {
    "token": "<128-char-token>"
  }
  ```

### `POST /users/validate/{token}`

Checks for a non-deleted token whose `expiryAt` is later than the current time.

- **Path parameter**: `token` (non-null string)
- **Response** (`200 OK`): Returns the associated `User` entity if valid, or an empty body (`null`) if invalid/expired/deleted.

### `GET /hello/say/{name}/{times}`

Simple utility/health endpoint that returns `"Hello <name><br>"` repeated `<times>` times.

---

## OAuth2 / OIDC Authorization Server

Configured in `src/main/java/com/ecommerce/userservice/security/SecurityConfig.java`:

- Uses `OAuth2AuthorizationServerConfiguration.applyDefaultSecurity(http)` with OpenID Connect 1.0 enabled (`.oidc(Customizer.withDefaults())`) and default `AuthorizationServerSettings`.
- Standard endpoints exposed automatically:
  - `GET /oauth2/authorize`
  - `POST /oauth2/token`
  - `GET /oauth2/jwks`
  - `POST /oauth2/revoke`
  - `POST /oauth2/introspect`
  - `GET /.well-known/openid-configuration`
  - `GET /.well-known/oauth-authorization-server`
  - `GET/POST /userinfo`
  - `GET /login` (form login)
- **User Lookup**: `CustomerDetailsService` implements `UserDetailsService` and loads users by `email` into `CusomUserDetails` with `CustomGrantedAuthority` entries derived from `Role.name`.
- **Custom JWT Claims**: For access tokens (`OAuth2TokenType.ACCESS_TOKEN`), `jwtTokenCustomizer()` adds:
  - `roles`: set of authorities with any leading `ROLE_` stripped
  - `userId`: numeric ID from `CusomUserDetails.getUserId()`
- **Client Registration**: Backed by `JpaRegisteredClientRepository` (`client` table). No client is seeded by default; in-memory client/user beans in `SecurityConfig.java` and the sample `saveDB()` test in `UserServiceApplicationTests.java` are commented out.

---

## Kafka Integration

`UserService.createUser()` serializes a `SendEmailEventDto` (`to`, `from`, `subject`, `body`) as JSON via Jackson `ObjectMapper` and publishes it using `KafkaTemplate<String, String>` to the topic:

```text
sendEmail
```

No Kafka broker or `spring.kafka.bootstrap-servers` property is configured in this repository yet, so Spring Kafka defaults to `localhost:9092`.

---

## Testing

```bash
./mvnw test
```

> Currently, all test methods inside `src/test/java/com/ecommerce/userservice/UserServiceApplicationTests.java` are commented out, and `Dockerfile` runs Maven with `-DskipTests`.

---

## Known Issues & Caveats

Reviewing the current codebase highlights several items worth addressing as the service evolves:

1. **Kafka is not included in `docker-compose.yml`**: Calling `POST /users/signup` attempts to publish to the `sendEmail` topic using default `localhost:9092` (which inside the container points to the app container itself). Either add Kafka to `docker-compose.yml` or pass `SPRING_KAFKA_BOOTSTRAP_SERVERS` pointing to an external broker. Also, `UserService.createUser()` currently populates `SendEmailEventDto` with hardcoded placeholder text.
2. **Table name mismatch for `AuthorizationConsent`**: `AuthorizationConsent.java` specifies `@Table(name = "`authorizationConsent`")`, while `V2__authorization_server_jpa.sql` creates `authorization_consent`. Because `spring.jpa.hibernate.ddl-auto=validate` is enabled and MySQL on Linux is case-sensitive by default, Hibernate schema validation will fail at startup on Docker unless the entity table name and migration match.
3. **Duplicate `SecurityFilterChain` beans**: Both `configs/SecurityConfigurations.java` and `security/SecurityConfig.java` declare `SecurityFilterChain` beans (and both disable CORS/CSRF and permit all requests). `SecurityConfigurations.java` also uses the deprecated `.and()` DSL.
4. **Sensitive fields in API responses**: `POST /users/login` returns the `Token` entity (including nested `User`) and `POST /users/validate/{token}` returns the `User` entity directly, exposing `hashedPassword` in JSON responses. Mapping responses to DTOs (like `UserDto`) is recommended.
5. **Ephemeral RSA signing keys**: `SecurityConfig.jwkSource()` generates a fresh 2048-bit RSA key pair in memory on every startup, invalidating previously issued JWTs after a restart.
6. **Logout behavior vs comment**: `UserController.logout()` notes returning `404` when a token doesn't exist, but `UserService.logout()` returns silently and the controller always returns `200 OK`.
7. **`.env` missing from `.gitignore`**: `.env` is ignored in `.dockerignore`, but not listed in `.gitignore`.
8. **Verbose debug settings**: `application.properties` enables `spring.jpa.show-sql=true` and `logging.level.org.springframework.security.*=TRACE`; consider turning these down for non-local environments.
9. **Naming typo**: `CusomUserDetails` (missing `t`) is referenced across `SecurityConfig` and `CustomerDetailsService`.
