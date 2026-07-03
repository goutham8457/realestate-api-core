# AI Real Estate Sales Platform - Core API

> Main REST API for the AI-Powered Real Estate Lead Generation & Sales Automation Platform.

---

## 🏗️ Architecture (Clean Architecture)

```
apps/api/
├── src/main/java/com/realestate/
│   ├── config/               # Spring configurations
│   │   ├── SecurityConfig.java
│   │   ├── CorsConfig.java
│   │   ├── JwtConfig.java
│   │   ├── RedisConfig.java
│   │   └── SwaggerConfig.java
│   ├── controller/           # REST Controllers
│   │   ├── auth/
│   │   ├── crm/
│   │   ├── project/
│   │   ├── booking/
│   │   ├── analytics/
│   │   └── admin/
│   ├── service/               # Business Logic
│   │   ├── impl/
│   │   └── interfaces/
│   ├── repository/            # Data Access (JPA)
│   ├── entity/                # JPA Entities
│   ├── dto/                   # Data Transfer Objects
│   │   ├── request/
│   │   └── response/
│   ├── mapper/               # Entity-DTO Mappers
│   ├── exception/             # Exception Handling
│   ├── security/              # Security Components
│   └── util/                  # Utilities
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/         # Flyway migrations
├── src/test/java/
├── pom.xml
└── Dockerfile
```

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 21 | Runtime |
| Spring Boot | 3.2.5 | Framework |
| Spring Security | 6.3 | Authentication |
| Spring Data JPA | 3.2.5 | Data Access |
| PostgreSQL | 15 | Primary Database |
| Redis | 7.2 | Cache & Sessions |
| Flyway | 10.10 | Database Migrations |
| JWT | 0.12.5 | Token Auth |
| Lombok | 1.18.30 | Boilerplate Reduction |

---

## 📋 Prerequisites

- Java JDK 21
- Maven 3.9+
- PostgreSQL 15
- Redis 7.2
- Docker Desktop (for local services)

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/goutham8457/realestate-api-core.git
cd realestate-api-core
```

### 2. Start Infrastructure (Docker)

```bash
cd ../realestate-infra
docker-compose up -d postgres redis minio
```

### 3. Configure Database

Create a `application-dev.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/realestate
    username: postgres
    password: postgres
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
```

### 4. Build & Run

```bash
mvn clean install
mvn spring-boot:run
```

The API will start at: **http://localhost:8080**

---

## 🔌 API Documentation

| Endpoint | Description |
|----------|-------------|
| `/swagger-ui.html` | Interactive API docs |
| `/api-docs` | OpenAPI spec |

---

## 📦 Key Modules

| Module | Description |
|--------|-------------|
| **Auth** | JWT authentication, registration, password management |
| **Users** | User management, roles, permissions |
| **Leads** | Lead capture, qualification, assignment |
| **Customers** | Customer profiles, KYC |
| **Projects** | Project management, layouts, plots |
| **Bookings** | Booking workflow, payments |
| **Site Visits** | Visit scheduling, tracking |
| **Call Logs** | Call recording, transcription |
| **Analytics** | Dashboard metrics, reports |

---

## 🔐 Security

- JWT Bearer Token Authentication
- Role-based Access Control (RBAC)
- Password hashing with BCrypt
- CORS configuration
- Rate limiting

---

## 📚 Related Repositories

| Repository | Purpose |
|------------|---------|
| [realestate-platform-web](https://github.com/goutham8457/realestate-platform-web) | Customer Portal |
| [realestate-admin](https://github.com/goutham8457/realestate-admin) | Admin Dashboard |
| [realestate-api-ai](https://github.com/goutham8457/realestate-api-ai) | AI Service |
| [realestate-api-notification](https://github.com/goutham8457/realestate-api-notification) | Notification Service |
| [realestate-shared](https://github.com/goutham8457/realestate-shared) | Shared Types |

---

## 📄 License

Private - All rights reserved.
