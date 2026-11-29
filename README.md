# Smart Task Manager

[![CI](https://github.com/ErdoganHuseyin/smart-task-manager/actions/workflows/ci.yml/badge.svg)](https://github.com/ErdoganHuseyin/smart-task-manager/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot-4-green)

A task management REST API with **AI built in**: type a sentence like
*"Dentist appointment tomorrow at 3pm, important"* and Claude turns it into a structured task
with a title, priority and due date. It can also write a short summary of your week.

Built with **Java 21, Spring Boot 4, PostgreSQL, Spring Security (JWT) and the Claude API**,
tested with **Testcontainers**, packaged with **Docker** and checked by **GitHub Actions** on every pull request.

## Live demo

**Swagger UI:** https://smart-task-manager-gd5e.onrender.com/swagger-ui.html

1. `POST /api/auth/register` with any email and a password of 8+ characters
2. `POST /api/auth/login`, copy the `accessToken`
3. Click **Authorize**, paste the token, then try `POST /api/tasks/ai`

> Runs on Render's free plan with a Neon PostgreSQL database. After 15 minutes without traffic the app sleeps,
> so the **first request can take about a minute**; after that it is fast.

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4 (Spring MVC), Bean Validation |
| Database | PostgreSQL 17, Spring Data JPA, Flyway |
| Security | Spring Security, OAuth2 Resource Server (JWT), BCrypt |
| AI | Anthropic Claude via the official Java SDK (structured output) |
| Docs | springdoc-openapi (Swagger UI) |
| Testing | JUnit 5, Mockito, MockMvc, Testcontainers |
| DevOps | Docker (multi-stage), Docker Compose, GitHub Actions |

## Features

- **Accounts:** register and log in; every request is authenticated with a JWT.
- **Private data:** users only ever see their own tasks; another user's task answers `404`, not `403`, so IDs leak nothing.
- **Task CRUD:** create, read, update, delete, change status. Lists are paged, sortable and filterable by status.
- **AI task creation:** `POST /api/tasks/ai` turns natural language into a task. Dates like "tomorrow" or "Friday evening" are resolved in the user's time zone.
- **AI weekly summary:** `GET /api/tasks/summary` gives a short summary of open, overdue and recently finished tasks.
- **Clear errors:** every error uses the standard [Problem Details](https://www.rfc-editor.org/rfc/rfc9457) format.

### AI in action

```http
POST /api/tasks/ai
{ "text": "Yarın saat 3'te dişçi randevusu, önemli" }
```

```json
{
  "id": 12,
  "title": "Dişçi randevusu",
  "description": null,
  "status": "TODO",
  "priority": "HIGH",
  "dueDate": "2026-11-29T12:00:00Z",
  "createdAt": "2026-11-28T13:05:41Z",
  "updatedAt": "2026-11-28T13:05:41Z"
}
```

"Yarın saat 3" (tomorrow at 3) became 15:00 Istanbul time, stored as UTC, and "önemli" (important) became `HIGH`.

## Architecture

```mermaid
flowchart LR
    Client -->|JWT| Security[Spring Security]
    Security --> Controllers
    Controllers --> Services
    Services --> Repos[Spring Data JPA]
    Repos --> DB[(PostgreSQL)]
    Services -->|AiClient interface| Claude[Claude API]
    Flyway -.->|schema migrations| DB
```

The code is split by feature, each with its own controller, service, repository and DTOs:

```
src/main/java/com/erdoganhuseyin/taskmanager
├── task/       Task CRUD (entity, repository, service, controller, dto/)
├── ai/         AI features: AiClient interface, ClaudeAiClient, AiTaskService
├── auth/       Register, login, current user
├── user/       User entity and repository
├── security/   JWT configuration, password hashing
└── common/     Global error handling
src/main/resources/db/migration   Flyway SQL migrations
```

## Design decisions

A few choices worth explaining:

| Decision | Why |
|---|---|
| **DTO records** instead of exposing entities | The API contract stays stable when the database changes, and clients cannot set fields like `id` or `owner`. |
| **Flyway** owns the schema, Hibernate only validates it | Schema changes are versioned, reviewed SQL, not something generated at startup. |
| **404 for other users' tasks** | A `403` would confirm the task exists. |
| **`AiClient` interface** in front of the Claude SDK | Tests mock it, so the suite runs without an API key and costs nothing. |
| **Structured output** for AI parsing | Claude must return JSON matching the `ParsedTask` schema, so there is no fragile text parsing. Invalid dates are dropped rather than failing the request. |
| **No `@Transactional` around the AI call** | The Claude call can take seconds; holding a database connection that long would exhaust the pool under load. |
| **Secrets only from environment variables** | `JWT_SECRET` and `ANTHROPIC_API_KEY` never appear in code, config files or the Docker image. |
| **Multi-stage Dockerfile**, non-root user | Small runtime image without build tools, and less damage if the app is compromised. |

## Getting started

### Option 1: everything in Docker

Requirements: only **Docker**.

```bash
docker compose --profile app up --build
```

The first build downloads dependencies and can take several minutes; later builds are cached.
Then open **http://localhost:8080/swagger-ui.html**.

To enable the AI endpoints, create a `.env` file next to `compose.yaml` (it is git-ignored):

```
ANTHROPIC_API_KEY=your-key-from-console.anthropic.com
```

Without a key the app still runs; only the AI endpoints answer `503`.

### Option 2: run from your IDE

Requirements: **JDK 21** and **Docker** (for PostgreSQL). Maven is not required; the project ships with the Maven Wrapper.

```bash
docker compose up -d        # PostgreSQL only
./mvnw spring-boot:run      # the app on http://localhost:8080
```

On Windows, use `mvnw.cmd` instead of `./mvnw`.

### Configuration

| Variable | Default | Purpose |
|---|---|---|
| `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` | local PostgreSQL | Database connection |
| `JWT_SECRET` | dev-only value | **Set a long random value in production** (at least 32 bytes) |
| `JWT_EXPIRATION` | `1h` | Token lifetime |
| `ANTHROPIC_API_KEY` | empty | Enables the AI endpoints |
| `AI_MODEL` | `claude-opus-5-5` (`claude-haiku-5-5` in Docker) | Claude model |
| `AI_TIME_ZONE` | `Europe/Istanbul` | Time zone used to resolve "tomorrow", "Friday", etc. |

## API

Full interactive docs: **Swagger UI** at `/swagger-ui.html`. Health check: `/actuator/health`.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Get a JWT |
| GET | `/api/auth/me` | Current user |
| GET | `/api/tasks` | List your tasks (paged, `?status=TODO`, `?sort=dueDate,asc`) |
| GET | `/api/tasks/{id}` | Get a task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| PATCH | `/api/tasks/{id}/status` | Change only the status |
| DELETE | `/api/tasks/{id}` | Delete a task |
| POST | `/api/tasks/ai` | **AI:** create a task from a sentence |
| GET | `/api/tasks/summary` | **AI:** summary of your week |

### Try it with curl

```bash
# 1. Register and log in
curl -X POST localhost:8080/api/auth/register -H "Content-Type: application/json" \
  -d '{"email": "demo@example.com", "password": "demo-password"}'

TOKEN=$(curl -s -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" \
  -d '{"email": "demo@example.com", "password": "demo-password"}' | jq -r .accessToken)

# 2. Create a task from plain language
curl -X POST localhost:8080/api/tasks/ai -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"text": "Finish the internship application by Friday evening"}'

# 3. List your tasks
curl localhost:8080/api/tasks -H "Authorization: Bearer $TOKEN"
```

Errors look like this:

```json
{"status": 404, "title": "Not Found", "detail": "Task not found: 99", "instance": "/api/tasks/99"}
```

## Testing

```bash
./mvnw verify
```

- **Unit tests** for services and pure logic (Mockito)
- **Web layer tests** for controllers and validation (MockMvc)
- **Integration tests** against a real PostgreSQL started by **Testcontainers**, including security and ownership rules
- The Claude API is mocked, so tests need no API key and make no paid calls

**CI:** every pull request runs the full test suite, then builds the Docker image and checks that the app starts and `/actuator/health` reports `UP`.

## Roadmap

- [x] Task CRUD API with PostgreSQL and Flyway
- [x] Registration, login and JWT; per-user data
- [x] AI: create tasks from natural language (Claude, structured output)
- [x] AI: weekly summary
- [x] GitHub Actions CI and Docker
- [x] Deployment: Docker on Render, PostgreSQL on Neon
- [ ] Refresh tokens
- [ ] Rate limiting for the AI endpoints
