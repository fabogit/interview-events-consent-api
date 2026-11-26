# interview-events-consent-api

> A production-ready NestJS REST service and immutable audit log engine designed for managing GDPR-compliant user notification preferences, consent states, and historical consent change events with PostgreSQL and Prisma ORM.

**Inception (First Commit):** `2025-01-02` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Event-Driven Backend / Consent Tracking`

---

## 📌 Architecture & Overview

`JobInterview_api-events` (internal package name `preference-center`) implements an event-driven consent management service designed for regulatory compliance (e.g., GDPR, CCPA). Rather than mutating user notification preferences in-place, the service models consent state modifications as an **Append-Only Event Log**. Every time a user opts into or out of a communication channel, an immutable `Event` record is stored with its associated `Consent` mutations.

### Domain Context
* **Technical Interview Assignment:** Built as an engineering assessment showcasing modern TypeScript, modular NestJS architecture, declarative validation, relational data modeling, and robust database lifecycle management.
* **Audit-Trailed Preference Tracking:** Retains a full temporal ledger of consent modifications (`email_notifications`, `sms_notifications`) linked to a unique user entity, enabling auditability and historical reconstruction of user choices over time.

### Key Architectural Patterns
* **Modular Clean Architecture:** Decoupled into domain modules (`UsersModule`, `EventsModule`) and foundational infrastructure (`PrismaModule`, `LifecycleService`, `AllExceptionsFilter`), adhering strictly to NestJS dependency injection patterns.
* **Append-Only Event Sourcing Pattern:** Historical event records (`Event`) are write-only audit snapshots. Updating preferences does not overwrite previous state; it appends a new discrete event referencing the user.
* **Cascade Lifecycle Management:** Implements relational database cascading (`onDelete: Cascade`) at both the database and Prisma schema level. Deleting a user cleanly purges associated event and consent records in a single coordinated operation.
* **Strict Request Validation & Transformation:** Leverages NestJS global `ValidationPipe` with payload whitelisting (`whitelist: true`), rejection of unknown properties (`forbidNonWhitelisted: true`), and automatic class-transformer type casting (`transform: true`).
* **Centralized Exception Sanitization:** Custom `AllExceptionsFilter` intercepts unhandled exceptions, provides unified structured JSON responses, logs execution contexts, and sanitizes stack traces in production environments.
* **Graceful Termination:** Dedicated `LifecycleService` implements `OnApplicationShutdown` to manage clean database pool teardowns upon receiving `SIGINT` or `SIGTERM`.

### Relational Entity-Relationship Diagram

```
+-------------------------------------------------------------+
|                            User                             |
+-------------------------------------------------------------+
| id        : UUID (PK)                                       |
| email     : String (Unique)                                 |
| createdAt : DateTime                                        |
| updatedAt : DateTime                                        |
+-------------------------------------------------------------+
                              | 1
                              |
                              | has many
                              v N
+-------------------------------------------------------------+
|                            Event                            |
+-------------------------------------------------------------+
| id        : UUID (PK)                                       |
| userId    : UUID (FK -> User.id, onDelete: Cascade)         |
| createdAt : DateTime                                        |
| [Index]   : @@index([userId])                               |
+-------------------------------------------------------------+
                              | 1
                              |
                              | contains
                              v N
+-------------------------------------------------------------+
|                           Consent                           |
+-------------------------------------------------------------+
| id        : UUID (PK)                                       |
| eventId   : UUID (FK -> Event.id, onDelete: Cascade)        |
| type      : ConsentType (email_notifications | sms_...)     |
| enabled   : Boolean                                         |
+-------------------------------------------------------------+
```

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (>= 20.x recommended, >= 18 supported), TypeScript 5.1, NestJS 10.0 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`)
* **Database & ORM:** PostgreSQL 16 (via Docker container `preference_center_postgres`), Prisma ORM 6.1.0 (`@prisma/client`, `prisma`)
* **Validation & Serializers:** `class-validator` 0.14, `class-transformer` 0.5
* **API Documentation:** Swagger / OpenAPI 3.0 (`@nestjs/swagger` 8.1, `swagger-ui-express` 5.0)
* **Testing Suite:** Jest 29.5, `ts-jest` 29.1, Supertest 7.0
* **Containerization & Tooling:** Docker Compose (v3.8), pnpm, ESLint, Prettier

---

## ✨ Features & Endpoints

* **User Management:** Create unique users via validated emails, retrieve paginated user directories with nested event relations, and execute cascade removals.
* **Immutable Event Ingestion:** Record multi-channel preference modifications in a single atomic database operation.
* **Enum-Enforced Channels:** Native support for `email_notifications` and `sms_notifications` defined as strongly typed PostgreSQL enums.
* **Dynamic Pagination:** Centralized `PaginationDto` with integer transformations, default parameters, and boundary limits (`min: 1`, `max: 100`).
* **Interactive OpenAPI UI:** Swagger interface auto-generated at `/api` detailing schema models and live execution capabilities.

### Key API Routes / Interfaces

| Method | Route | Description | Request Body / Query Params | Status Codes |
|---|---|---|---|---|
| `POST` | `/users` | Registers a new user with a unique email address. | `{"email": "user@example.com"}` | `201 Created`, `400 Bad Request`, `409 Conflict` |
| `GET` | `/users` | Retrieves a paginated list of users including their event history. | `?page=1&limit=25` | `200 OK` |
| `DELETE` | `/users/:id` | Deletes a user by UUID and cascades deletion to all related events. | Param: `:id` (UUID) | `200 OK`, `404 Not Found` |
| `POST` | `/events` | Appends a new consent change event containing one or more channel updates. | `{"userId": "UUID", "consents": [{"id": "email_notifications", "enabled": true}]}` | `201 Created`, `400 Bad Request`, `404 Not Found`, `500 Internal Error` |
| `GET` | `/events` | Retrieves a paginated list of all recorded consent events across the system. | `?page=1&limit=25` | `200 OK` |
| `GET` | `/api` | Interactive Swagger UI documentation and OpenAPI explorer. | None | `200 OK` |

---

## 🚀 Getting Started

### Prerequisites

* **Node.js**: `>= 20.x` (or LTS `>= 18.x`)
* **Package Manager**: `pnpm` (recommended, uses `pnpm-lock.yaml`) or `npm`
* **Docker & Docker Compose**: Required for running the local PostgreSQL container

---

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/fabogit/interview-events-consent-api.git
   cd interview-events-consent-api
   ```

2. **Install project dependencies:**
   ```bash
   pnpm install
   ```

---

### Environment Configuration

Create a local `.env` configuration file in the project root:

```bash
cp .env.example .env
```

Ensure the configuration matches your local database settings:

```env
PORT=3000
NODE_ENV=development
DATABASE_URL="postgresql://user:password@localhost:5432/preference_center"
```

---

### Database Provisioning & Migrations

1. **Start the PostgreSQL database service:**
   ```bash
   docker compose up -d
   ```

2. **Run Prisma migrations to apply database schema:**
   ```bash
   pnpm run prisma:migrate
   ```

3. **Generate the Prisma client artifacts:**
   ```bash
   pnpm run prisma:generate
   ```

---

### Running the Application

```bash
# Development mode with Hot-Reload / Watch
pnpm run start:dev

# Debug mode
pnpm run start:debug

# Build production bundle
pnpm run build

# Start production server
pnpm run start:prod
```

Once running, navigate to:
* **API Server:** `http://localhost:3000`
* **Swagger Documentation:** `http://localhost:3000/api`

---

### Running Tests

```bash
# Execute unit tests
pnpm test

# Run tests in watch mode
pnpm run test:watch

# Generate test coverage reports
pnpm run test:cov

# Run end-to-end integration tests
pnpm run test:e2e
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
