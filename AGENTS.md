# AGENTS.md — Financial Products Service

## 1. Stack

| Technology | Role |
|---|---|
| **Java 21** | Primary language (use virtual threads / Project Loom where applicable) |
| **Spring Boot 3.x** | Application framework (REST, validation, security, actuator) |
| **Spring Data MongoDB** | ODM layer for MongoDB document persistence |
| **Spring Data Redis** | Caching, distributed locking, session/rate-limit state |
| **MongoDB 7.x** | Primary document store for loans, cards, applications, workflows |
| **Redis 7.x** | Cache-aside layer, idempotency keys, distributed locks for approval workflows |
| **Lettuce** | Async Redis client (bundled with Spring Data Redis) |
| **Spring State Machine** | Loan and card application workflow state transitions |
| **Spring Security** | JWT-based authentication and role-based access control |
| **MapStruct** | DTO ↔ domain model mapping (compile-time, no reflection) |
| **Lombok** | Boilerplate reduction (`@Builder`, `@Data`, `@Slf4j`) |
| **Bean Validation (Jakarta)** | Request payload validation (`@Valid`, custom validators) |
| **Micrometer + Prometheus** | Metrics collection and exposure |
| **Resilience4j** | Circuit breaker, retry, rate limiter for external calls |
| **Testcontainers** | Spin up real MongoDB and Redis instances in integration tests |
| **JUnit 5 + Mockito** | Unit testing framework |
| **AssertJ** | Fluent assertions |
| **Maven** | Build tool (use Maven Wrapper `mvnw`) |
| **Docker / Docker Compose** | Containerisation and local dev environment |
| **GitHub Actions** | CI pipeline |

---

## 2. Project Structure

```
financial-products-service/
├── .github/
│   └── workflows/
│       └── ci.yml                        # GitHub Actions pipeline
├── docker/
│   ├── Dockerfile                        # Multi-stage production image
│   └── docker-compose.yml               # Local dev: app + MongoDB + Redis
├── src/
│   ├── main/
│   │   ├── java/com/company/financialproducts/
│   │   │   ├── FinancialProductsApplication.java   # Spring Boot entry point
│   │   │   │
│   │   │   ├── config/
│   │   │   │   ├── MongoConfig.java               # MongoDB client, indexes, codec config
│   │   │   │   ├── RedisConfig.java               # RedisTemplate, cache manager, TTL config
│   │   │   │   ├── SecurityConfig.java            # JWT filter chain, RBAC rules
│   │   │   │   ├── StateMachineConfig.java        # Loan & card workflow state definitions
│   │   │   │   └── ResilienceConfig.java          # Circuit breaker / retry bean definitions
│   │   │   │
│   │   │   ├── loan/
│   │   │   │   ├── api/
│   │   │   │   │   ├── LoanApplicationController.java   # POST /loans/applications
│   │   │   │   │   ├── LoanApprovalController.java      # POST /loans/{id}/approve|reject
│   │   │   │   │   └── LoanRepaymentController.java     # POST /loans/{id}/repayments
│   │   │   │   ├── domain/
│   │   │   │   │   ├── LoanApplication.java        # MongoDB document (@Document)
│   │   │   │   │   ├── LoanDisbursement.java       # Embedded disbursement record
│   │   │   │   │   ├── RepaymentSchedule.java      # Embedded repayment schedule
│   │   │   │   │   └── LoanStatus.java             # Enum: PENDING, APPROVED, DISBURSED, CLOSED, REJECTED
│   │   │   │   ├── dto/
│   │   │   │   │   ├── LoanApplicationRequest.java
│   │   │   │   │   ├── LoanApplicationResponse.java
│   │   │   │   │   ├── LoanApprovalRequest.java
│   │   │   │   │   └── RepaymentRequest.java
│   │   │   │   ├── mapper/
│   │   │   │   │   └── LoanMapper.java             # MapStruct interface
│   │   │   │   ├── repository/
│   │   │   │   │   └── LoanApplicationRepository.java  # Spring Data MongoDB repo
│   │   │   │   ├── service/
│   │   │   │   │   ├── LoanApplicationService.java
│   │   │   │   │   ├── LoanApprovalService.java
│   │   │   │   │   └── LoanRepaymentService.java
│   │   │   │   └── workflow/
│   │   │   │       ├── LoanStateMachineFactory.java
│   │   │   │       └── LoanStateMachineListener.java
│   │   │   │
│   │   │   ├── card/
│   │   │   │   ├── api/
│   │   │   │   │   ├── CardApplicationController.java  # POST /cards/applications
│   │   │   │   │   ├── CardManagementController.java   # GET|PATCH /cards/{id}
│   │   │   │   │   └── CardActivationController.java   # POST /cards/{id}/activate
│   │   │   │   ├── domain/
│   │   │   │   │   ├── CardApplication.java       # MongoDB document
│   │   │   │   │   ├── Card.java                  # MongoDB document
│   │   │   │   │   ├── TransactionLimit.java      # Embedded value object
│   │   │   │   │   └── CardStatus.java            # Enum: PENDING, ACTIVE, BLOCKED, CANCELLED
│   │   │   │   ├── dto/
│   │   │   │   │   ├── CardApplicationRequest.java
│   │   │   │   │   ├── CardApplicationResponse.java
│   │   │   │   │   ├── CardActivationRequest.java
│   │   │   │   │   └── TransactionLimitRequest.java
│   │   │   │   ├── mapper/
│   │   │   │   │   └── CardMapper.java
│   │   │   │   ├── repository/
│   │   │   │   │   ├── CardApplicationRepository.java
│   │   │   │   │   └── CardRepository.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── CardApplicationService.java
│   │   │   │   │   ├── CardActivationService.java
│   │   │   │   │   └── CardManagementService.java
│   │   │   │   └── workflow/
│   │   │   │       └── CardStateMachineFactory.java
│   │   │   │
│   │   │   ├── common/
│   │   │   │   ├── audit/
│   │   │   │   │   └── AuditDocument.java         # Base class: createdAt, updatedAt, createdBy
│   │   │   │   ├── cache/
│   │   │   │   │   └── CacheKeyGenerator.java     # Consistent Redis key naming
│   │   │   │   ├── exception/
│   │   │   │   │   ├── GlobalExceptionHandler.java  # @RestControllerAdvice
│   │   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   │   ├── WorkflowException.java
│   │   │   │   │   └── DuplicateApplicationException.java
│   │   │   │   ├── idempotency/
│   │   │   │   │   └── IdempotencyFilter.java     # Redis-backed idempotency key check
│   │   │   │   ├── lock/
│   │   │   │   │   └── DistributedLockService.java  # Redisson or Lettuce-based locking
│   │   │   │   ├── security/
│   │   │   │   │   ├── JwtAuthFilter.java
│   │   │   │   │   └── JwtTokenProvider.java
│   │   │   │   └── validation/
│   │   │   │       ├── ValidCurrency.java          # Custom constraint annotation
│   │   │   │       └── CurrencyValidator.java
│   │   │   │
│   │   │   └── health/
│   │   │       └── FinancialProductsHealthIndicator.java  # Custom actuator health check
│   │   │
│   │   └── resources/
│   │       ├── application.yml                    # Base config (profiles: dev, prod)
│   │       ├── application-dev.yml               # Local dev overrides
│   │       ├── application-prod.yml              # Production config (secrets via env vars)
│   │       └── logback-spring.xml                # Structured JSON logging (prod), console (dev)
│   │
│   └── test/
│       ├── java/com/company/financialproducts/
│       │   ├── loan/
│       │   │   ├── api/
│       │   │   │   ├── LoanApplicationControllerTest.java   # MockMvc unit tests
│       │   │   │   └── LoanApprovalControllerTest.java
│       │   │   ├── service/
│       │   │   │   ├── LoanApplicationServiceTest.java      # Mockito unit tests
│       │   │   │   ├── LoanApprovalServiceTest.java
│       │   │   │   └── LoanRepaymentServiceTest.java
│       │   │   └── integration/
│       │   │       └── LoanApplicationIntegrationTest.java  # Testcontainers
│       │   ├── card/
│       │   │   ├── api/
│       │   │   │   └── CardApplicationControllerTest.java
│       │   │   ├── service/
│       │   │   │   ├── CardApplicationServiceTest.java
│       │   │   │   └── CardActivationServiceTest.java
│       │   │   └── integration/
│       │   │       └── CardIntegrationTest.java
│       │   └── common/
│       │       ├── idempotency/
│       │       │   └── IdempotencyFilterTest.java
│       │       └── lock/
│       │           └── DistributedLockServiceTest.java
│       └── resources/
│           └── application-test.yml              # Test-specific config (Testcontainers ports)
│
├── tasks.md                                      # Agent-generated task checklist (see §3)
├── pom.xml                                       # Maven build descriptor
├── .mvn/wrapper/
│   └── maven-wrapper.properties                 # Pin Maven version
├── .gitignore
└── README.md
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder.

### Step 1 — Read & Analyse Specifications
- Read all story-level spec documents provided for this service.
- Identify every domain entity, workflow state, API endpoint, and external dependency.
- Note all acceptance criteria and non-functional requirements (SLAs, idempotency, concurrency).

### Step 2 — Create `tasks.md`
- Create `tasks.md` at the project root before writing any code.
- Break work into numbered tasks with sub-tasks and checkboxes.
- Group tasks by domain: `[INFRA]`, `[LOAN]`, `[CARD]`, `[COMMON]`, `[TEST]`, `[CI]`.
- Example format:
  ```markdown
  ## Tasks

  ### [INFRA]
  - [ ] 1. Initialise Maven project with Spring Boot 3.x parent POM
  - [ ] 2. Configure MongoDB and Redis connections in application.yml
  - [ ] 3. Create multi-stage Dockerfile

  ### [LOAN]
  - [ ] 4. Implement LoanApplication domain document
  - [ ] 5. Implement loan state machine (PENDING → APPROVED → DISBURSED → CLOSED)
  ...
  ```
- Check off tasks (`[x]`) as they are completed.

### Step 3 — Implement
- Follow the project structure in §2 exactly.
- Implement in this order:
  1. `pom.xml` and Maven wrapper
  2. `application.yml` files and config classes
  3. Domain documents and enums
  4. Repositories
  5. Service layer (business logic)
  6. State machine configurations
  7. DTOs and MapStruct mappers
  8. REST controllers
  9. Exception handlers and common utilities
  10. Security filter chain
  11. Docker and CI files

### Step 4 — Test
- Write unit tests alongside each implementation class (not after all code is done).
- Write integration tests using Testcontainers after each domain slice is complete.
- Run tests with:
  ```bash
  ./mvnw verify
  ```
- Confirm coverage report is generated by JaCoCo (see §5).

### Step 5 — Validate
- Run the full application locally with Docker Compose:
  ```bash
  docker compose -f docker/docker-compose.yml up --build
  ```
- Verify actuator health endpoint responds:
  ```bash
  curl http://localhost:8080/actuator/health
  ```
- Confirm all `tasks.md` checkboxes are checked.
- Confirm CI pipeline file is syntactically valid (use `act` locally or push to a branch).

---

## 4. Coding Conventions

### Naming
| Artefact | Convention | Example |
|---|---|---|
| Classes | `PascalCase` | `LoanApplicationService` |
| Methods | `camelCase` | `processLoanApplication()` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_LOAN_AMOUNT` |
| MongoDB collections | `snake_case` plural | `loan_applications` |
| Redis keys | `service:domain:id:field` | `fp:loan:abc123:status` |
| REST endpoints | `kebab-case` nouns, plural | `/loans/applications`, `/cards/{id}/activate` |
| DTOs | Suffix with `Request` / `Response` | `LoanApplicationRequest` |
| Test classes | Suffix with `Test` | `LoanApplicationServiceTest` |

### Architecture Patterns
- **Layered architecture**: Controller → Service → Repository. No repository calls from controllers. No domain logic in controllers.
- **Domain documents** are annotated with `@Document(collection = "...")`. They must not be exposed directly as API responses — always map to DTOs via MapStruct.
- **Immutable DTOs**: Use `record` types for response DTOs where possible; use `@Builder` + `@Value` (Lombok) for request DTOs that require validation.
- **State transitions** must only occur through Spring State Machine — never mutate `LoanStatus` or `CardStatus` fields directly in service code.
- **Distributed locking**: Acquire a Redis lock before any approval or disbursement state transition to prevent concurrent processing of the same application.
- **Idempotency**: All `POST` endpoints that create or mutate financial state must accept and honour an `Idempotency-Key` header backed by Redis with a 24-hour TTL.
- **Cache-aside pattern**: Use `@Cacheable` / `@CacheEvict` on service methods for read-heavy queries (e.g., card details, loan status). Always evict on write.
- **Error handling**: All exceptions must propagate to `GlobalExceptionHandler`. Never swallow exceptions silently. Return RFC 7807 Problem Detail JSON responses.
- **Logging**: Use `@Slf4j`. Log at `INFO` for business events, `DEBUG` for diagnostic traces, `ERROR` for exceptions with full stack trace. Never log P