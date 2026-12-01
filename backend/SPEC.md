# Backend Specification — Coding Tycoon

> Authoritative technical reference for the backend. Read before any backend work.
> Update this document whenever an API contract or architecture decision changes.

---

## Tech Stack

| Concern | Choice |
|---------|--------|
| Language | Java 25 |
| Framework | Quarkus 4.x (Jackson 3, Hibernate ORM 7) |
| API style | JAX-RS (RESTEasy Reactive) + Jackson |
| ORM | Hibernate ORM with Panache (Active Record) |
| Database | PostgreSQL 16 |
| AI | Quarkus LangChain4j 2.0.0 + Ollama with Qwen2.5-Coder 7B (`qwen2.5-coder:7b`, about 4.7 GB), behind ports; `codingtycoon.ai.provider` picks `stub` (default, seed tasks) or `ollama` |
| Observability | Quarkus OpenTelemetry: OTLP logs, traces and metrics to LGTM (`observability/README.md`) |
| Auth | Auth0 OIDC (JWT validation via `quarkus-oidc`) |
| Validation | Hibernate Validator (`@Valid`, `@NotNull`, etc.) |
| Health | SmallRye Health (`/q/health`) |
| Tests | JUnit (`quarkus-junit`), REST Assured, Quarkus Dev Services (Testcontainers) |

---

## Architecture

The backend uses **DDD-style package structure** combined with **light Hexagonal Architecture** at external boundaries (AI and persistence).

Dependency direction: `Resource → Service → Port interface ← Adapter (Ollama / Panache)`

- **Resources** are HTTP adapters (in). They parse requests and build responses. No business logic.
- **Services** are the domain core. They only depend on port interfaces and domain classes — never on LangChain4j or Panache directly.
- **Ports** are interfaces the service defines for what it needs (`ReviewAiPort`, `TaskRepository`).
- **Adapters** implement ports using real infrastructure (`OllamaReviewAdapter`, `JpaTaskRepository`).

This keeps services independently testable — swap the adapter for a mock and the service never knows.

## Module Structure

```
backend/src/main/java/dev/codingtycoon/
├── task/
│   ├── Task.java                    Entity: title, description, acceptanceCriteria, difficulty, tags, status
│   ├── TaskRepository.java          Port (interface) — persistence boundary
│   ├── JpaTaskRepository.java       Adapter — Panache implementation
│   ├── TaskAiPort.java              Port (interface) — AI boundary; adapters live in ai/<provider>
│   ├── TaskService.java             Domain core: business logic, orchestration
│   └── TaskResource.java            Adapter (HTTP in): POST /api/tasks/generate, GET /api/tasks/today
│
├── review/                          (Phase 5)
│   ├── Review.java                  Entity: one review per push (status, verdict, summary, comments, criteria, queue columns)
│   ├── ReviewComment.java           Entity: path, 1-based line in the pushed file, severity, body
│   ├── ReviewCriterion.java         Entity: position in the task's criteria list, met
│   ├── ReviewStatus / ReviewVerdict / Severity  Enums
│   ├── ReviewRepository.java        Port (interface)
│   ├── JpaReviewRepository.java     Adapter — Panache
│   ├── ReviewQueue.java             Port: enqueue, claimNext, complete, retryLater, releaseStuck (our types only)
│   ├── queue/db/DbReviewQueue.java  Adapter: the reviews table is the queue (FOR UPDATE SKIP LOCKED)
│   ├── ReviewAiPort.java            Port (interface) — AI boundary: ReviewRequest → Optional<ReviewResult>
│   ├── ReviewService.java           Domain core: queues on SubmissionPushed (same transaction), prepare/succeed/fail for the worker, retry, latest
│   ├── ReviewResultValidator.java   Checks a reviewer answer against the push (paths, lines, criteria count) before it is stored
│   ├── ReviewSettings.java          Config mapping codingtycoon.review.* (target, timeout, max failures, backoff, stuck-after, poll interval)
│   ├── ReviewSettingsCheck.java     Fails startup on settings that can't work together
│   ├── worker/ReviewWorker.java     Scheduled: releases stuck reviews, claims one, calls the reviewer outside any transaction. Ports only
│   ├── ReviewResponse.java          Response: { id, submissionId, attemptNumber, status, verdict, summary, comments, criteria, createdAt, reviewedAt, targetSeconds }
│   └── ReviewResource.java          Adapter (HTTP in): GET /api/reviews/latest, POST /api/reviews/{id}/retry
│
├── profile/
│   ├── PlayerProfile.java           Entity: userId (Auth0 sub), onboarding settings
│   ├── SkillProfile.java            Entity: strengths, weakPoints, improvementSignals (JSON arrays)
│   ├── ProfileRepository.java       Port (interface)
│   ├── JpaProfileRepository.java    Adapter — Panache
│   ├── SkillAiPort.java             Port (interface) — AI boundary
│   ├── (OllamaSkillAdapter lives in ai/ollama, Phase 6)
│   ├── ProfileService.java          Domain core
│   └── ProfileResource.java         Adapter (HTTP in): POST /api/profile, GET /api/profile, GET /api/profile/skill
│
├── user/
│   ├── User.java                    Entity: sub (Auth0), email, createdAt
│   ├── UserRepository.java          Port (interface)
│   ├── JpaUserRepository.java       Adapter — Panache
│   ├── UserService.java             Domain core
│   └── UserResource.java            Adapter (HTTP in): GET /api/me
│
├── codebase/                        (Phase 3)
│   ├── CodebaseRepository.java      Port (interface): list files / read file for a codebase key
│   ├── ClasspathCodebaseRepository.java  Adapter: static files under resources/codebases/<key>/
│   ├── CodebaseService.java         Domain core: resolves the player's active task to its codebase; index allow-list
│   ├── CodebaseFilesResponse.java   Response: { codebase, focusFiles, files }
│   ├── CodebaseFileResponse.java    Response: { path, content }
│   └── CodebaseResource.java        Adapter (HTTP in): GET /api/codebase/files, GET /api/codebase/files/{path}
│
├── submission/                      (Phase 4)
│   ├── Submission.java              Entity: one push (taskId, playerProfileId, attemptNumber, commitMessage, submittedAt UTC, files)
│   ├── SubmissionFile.java          Entity: one pushed file's full content
│   ├── SubmissionRepository.java    Port (interface)
│   ├── JpaSubmissionRepository.java Adapter — Panache
│   ├── SubmissionService.java       Domain core: validates a push against the task's focus files, stores it, calls TaskService.submit
│   ├── SubmissionPushed.java        CDI event fired inside the push transaction; the review domain observes it
│   ├── CreateSubmissionRequest.java Request: { commitMessage, files: [{ path, content }] }
│   ├── SubmissionResponse.java      Response: { id, taskId, attemptNumber, commitHash, commitMessage, submittedAt, files }
│   └── SubmissionResource.java      Adapter (HTTP in): POST /api/submissions, GET /api/submissions/latest
│
├── progress/                        (Phase 7)
│   ├── XpEvent.java                 Entity: ledger row (playerProfileId, taskId, amount, reason, createdAt UTC)
│   ├── XpReason.java                Enum: TASK_APPROVED, FIRST_TRY_BONUS
│   ├── XpEventRepository.java       Port (interface)
│   ├── JpaXpEventRepository.java    Adapter — Panache
│   ├── StreakCalculator.java        Pure date logic: current/longest run of active days, `today` passed in
│   ├── Streak.java                  Value: current, longest
│   ├── ProgressService.java         Domain core: awards XP on approval (called by TaskService), computes totals and streak
│   ├── ProgressResponse.java        JSON: level (mock), totalXp, xpToday, currentStreak, longestStreak, approvedTodayTaskTitle
│   └── ProgressResource.java        Adapter (HTTP in): GET /api/progress
│
├── shared/
│   ├── Transactions.java            Port: run work in its own transaction (keeps slow AI calls outside one)
│   └── QuarkusTransactions.java     Adapter — QuarkusTransaction.requiringNew()
│
└── ai/                              AI providers. Only this tree knows a provider exists.
    ├── AiProvider.java              Enum: STUB, OLLAMA
    ├── AiProviders.java             Produces each AI port from `codingtycoon.ai.provider` (runtime)
    ├── stub/StubTaskAdapter.java    No AI: returns empty, so players get seed tasks
    ├── stub/StubReviewAdapter.java  No AI: attempt 1 → CHANGES_REQUESTED (one comment per severity), later → APPROVED
    └── ollama/
        ├── OllamaTaskAdapter.java   LangChain4j ChatModel + prompts/task-generator.txt, JSON mode, fault tolerance
        ├── OllamaReviewAdapter.java ChatModel + prompts/code-reviewer.txt; JSON shape check; TypedGuard from codingtycoon.review.timeout
        └── AiUnavailableException.java  Server unreachable: the only failure that is retried
```

---

## REST API Conventions

| Convention | Rule |
|---|---|
| Base path | `/api` |
| Versioning | None for MVP |
| Success format | Plain JSON body |
| Error format | `{ "error": "ErrorType", "message": "Human-readable detail", "status": 400 }` |
| Dates | ISO 8601 UTC strings |
| IDs | `Long` (auto-increment, Panache default) |

### Progress API

`GET /api/progress` (authenticated) → `200`

```json
{ "level": "X", "totalXp": 300, "xpToday": 100, "currentStreak": 2, "longestStreak": 3, "approvedTodayTaskTitle": "Add a REST endpoint" }
```

- `level` is a mock: always `"X"` (`ProgressService.MOCK_LEVEL`) until the level model exists. Only this value will change.
- XP: `100` per approved task (`ProgressService.XP_PER_APPROVED_TASK`), awarded once per task when `TaskService.applyReviewVerdict` moves it to `APPROVED`. Approval on attempt 1 also pays `50` (`XP_FIRST_TRY_BONUS`, reason `FIRST_TRY_BONUS`); later attempts earn no bonus and are never capped. Both count in `GET /api/progress` totals; the streak counts `TASK_APPROVED` days only.
- `PATCH /api/tasks/{id}/status` only accepts the player transition `ASSIGNED → IN_PROGRESS` on the caller's own tasks. Another player's task returns `404`, and any other transition returns `422`. `SUBMITTED` is reached only by a push (`POST /api/submissions`), through `TaskService.submit`. `APPROVED` and `CHANGES_REQUESTED` are set only through `TaskService.applyReviewVerdict`, which has no HTTP endpoint.
- A "day" is a UTC calendar day. `xpToday` sums today's events.
- Streak: consecutive days with at least one `TASK_APPROVED` event. `currentStreak` counts a run ending today or yesterday (so it isn't lost before today's work), otherwise `0`.
- `approvedTodayTaskTitle`: the latest task approved today, or `null`. The End of Day screen reads it from here.
- One task per UTC day: once a task is approved today, `GET /api/tasks/today` returns that `APPROVED` task (200) instead of creating one, and `POST /api/tasks/generate` answers 409. A new task is assigned the next UTC day.
- `401` without a token, `404` if the player has no profile.

### HTTP Status Codes

| Code | When |
|------|------|
| 200 | Successful GET / action |
| 201 | Successful POST that creates a resource (include `Location` header) |
| 400 | Malformed request body |
| 401 | Missing or invalid JWT |
| 403 | Valid JWT but insufficient permissions |
| 404 | Resource not found |
| 422 | Request understood but fails validation |
| 500 | Unexpected server error |

### Codebase API (Phase 3)

Read-only. Both endpoints require a Bearer token and resolve the codebase from the player's active (non-`APPROVED`) task. Any other HTTP method returns `405`.

| Method | Path | Response | Errors |
|---|---|---|---|
| GET | `/api/codebase/files` | `{ "codebase": "shopfront", "focusFiles": ["src/..."], "files": ["README.md", ...] }` (flat, sorted) | 401; 404 no active task / unknown codebase |
| GET | `/api/codebase/files/{path: .+}` | `{ "path": "...", "content": "..." }` (UTF-8 text) | 401; 404 path not in `index.txt` (includes `../`, absolute and URL-encoded traversal) |

Codebases live in `src/main/resources/codebases/<key>/` with an `index.txt` listing every file (one relative path per line, sorted). The index is the allow-list: only listed paths are ever read, and `CodebaseIndexTest` keeps it in sync with the files. Task responses (`/api/tasks/*`) include `codebaseKey` and `focusFiles`.

### Submission API (Phase 4)

A push from the VCS panel. Both endpoints require a Bearer token and work on the player's active task. Full file contents are stored, not diffs: the browser shows the diff, and the Phase 5 reviewer needs whole files.

| Method | Path | Response | Errors |
|---|---|---|---|
| POST | `/api/submissions` | 201 `{ id, taskId, attemptNumber, commitHash, commitMessage, submittedAt, files: [{ path, content }] }`; the task moves to `SUBMITTED` | 401; 400 malformed JSON; 422 with one message for the first problem (below) |
| GET | `/api/submissions/latest` | 200 the active task's last push, same shape | 401; 204 no active task or no push yet |

A push is rejected with `422` when: there is no body; there is no active task, or it isn't `IN_PROGRESS` or `CHANGES_REQUESTED`; the commit message is blank or over 72 characters (it is stored trimmed); `files` is empty; a path is not one of the task's focus files (this covers `../` paths) or appears twice; a file has no content, is over 64 KB in UTF-8, or equals the codebase original. `attemptNumber` counts the task's pushes, and a unique `(task_id, attempt_number)` stops two simultaneous pushes from sharing an attempt. `commitHash` is decorative: the first 7 hex characters of MD5(`taskId:playerProfileId:attemptNumber`), computed on read and not stored, so the VCS panel can show a Git-looking id.

### Review API (Phase 5)

Reviews are created only by a push: `POST /api/submissions` saves a `PENDING` review and enqueues it in the same transaction, so a push never exists without its review. There is no endpoint that starts a review.

| Method | Path | Response | Errors |
|---|---|---|---|
| GET | `/api/reviews/latest` | 200 `{ id, submissionId, attemptNumber, status, verdict, summary, comments: [{ path, line, severity, body }], criteria: [{ position, met }], createdAt, reviewedAt, targetSeconds }` | 401; 204 the newest task has no push yet |
| POST | `/api/reviews/{id}/retry` | 200 the review, now `PENDING` with its failures reset (Screen 11b's Retry). Starts no model call | 401; 404 unknown or another player's review; 422 not `FAILED` |

The review is the one of the latest push for the player's newest task, active or just approved, so it stays visible after approval. Only the caller's own pushes are read. Comments are sorted Must fix → Suggestion → Praise, then by path and line. A `FAILED` review is returned with its status and no verdict. `targetSeconds` is `codingtycoon.review.target-duration` (env `CODINGTYCOON_REVIEW_TARGET_DURATION`, default `30s`): the UI says a review is taking longer than usual past it. It is not a timeout. The Review tab polls this endpoint every 3 s while the status is `PENDING` or `RUNNING`.

**Statuses and the worker.** `PENDING` (queued, or waiting for a retry) → `RUNNING` (claimed by a worker) → `DONE` (verdict stored and applied to the task in one transaction, XP paid on approval) or, after `max-failures` failures on our side, `FAILED`. A failure (timeout, outage, an answer that fails `ReviewResultValidator`) goes back to `PENDING` with a doubling backoff; the task stays `SUBMITTED` and the attempt number doesn't change. A review `RUNNING` longer than `stuck-after` (backend restarted mid-call) is put back to `PENDING`. One review at a time per instance; more instances scale out, and `FOR UPDATE SKIP LOCKED` keeps them from sharing a review. Settings: `codingtycoon.review.*`, see `docs/STAGING_DEPLOY.md` "Review timing". `WorkerBoundaryTest` keeps JPA, HTTP and providers out of `review.worker`.

---

## Data Model Overview

```
User
  id         BIGINT PK
  sub        VARCHAR UNIQUE   -- Auth0 sub claim
  email      VARCHAR
  created_at TIMESTAMP

PlayerProfile
  id         BIGINT PK
  user_id    BIGINT FK → User  UNIQUE
  language   VARCHAR          -- "Java"
  framework  VARCHAR          -- "Spring Boot"
  seniority  VARCHAR          -- "Junior"
  -- topics stored via join table (see below)

Topic
  id   BIGINT PK
  name VARCHAR UNIQUE         -- "REST APIs", "CRUD", "OOP", "Clean Code", "Git Workflow"
  slug VARCHAR UNIQUE         -- "rest-apis", "crud", "oop", "clean-code", "git-workflow"

PlayerProfileTopic             -- join table (many-to-many)
  profile_id BIGINT FK → PlayerProfile
  topic_id   BIGINT FK → Topic
  PRIMARY KEY (profile_id, topic_id)

Task
  id                BIGINT PK
  player_profile_id BIGINT FK → PlayerProfile
  title             VARCHAR
  description       TEXT
  acceptance_criteria TEXT
  difficulty        VARCHAR
  tags              TEXT[]
  codebase_key      VARCHAR    -- default 'shopfront' (V7)
  focus_files       TEXT       -- comma-separated codebase paths, default '' (V7)
  status            VARCHAR    -- ASSIGNED | IN_PROGRESS | SUBMITTED | APPROVED | CHANGES_REQUESTED
  created_at        TIMESTAMP
  -- at most one non-APPROVED task per player_profile_id: partial unique index (V9)

Submission                     -- table submissions (V10)
  id                BIGINT PK
  task_id           BIGINT FK → Task
  player_profile_id BIGINT FK → PlayerProfile
  attempt_number    INT        -- 1, 2, 3… per task
  commit_message    VARCHAR(72)
  submitted_at      TIMESTAMP  -- UTC
  UNIQUE (task_id, attempt_number)

SubmissionFile                 -- table submission_files (V10)
  id            BIGINT PK
  submission_id BIGINT FK → Submission
  path          VARCHAR(500) -- one of the task's focus files
  content       TEXT         -- full content after the player's edits
  UNIQUE (submission_id, path)

Review                         -- table reviews (V11); also the DB review queue
  id              BIGINT PK
  submission_id   BIGINT FK → Submission  UNIQUE, ON DELETE CASCADE  -- one review per push
  status          VARCHAR(20) -- PENDING | RUNNING | DONE | FAILED
  verdict         VARCHAR     -- APPROVED | CHANGES_REQUESTED, null until DONE
  summary         VARCHAR(500)
  failure_count   INT         -- default 0
  next_attempt_at TIMESTAMP   -- UTC; not claimable before this
  created_at, started_at, reviewed_at  TIMESTAMP  -- UTC
  INDEX (status, next_attempt_at)

ReviewComment                  -- table review_comments (V11)
  id        BIGINT PK
  review_id BIGINT FK → Review  ON DELETE CASCADE
  path      VARCHAR
  line      INT        -- 1-based, in the pushed file
  severity  VARCHAR    -- MUST_FIX | SUGGESTION | PRAISE
  body      TEXT

ReviewCriterion                -- table review_criteria (V11)
  id        BIGINT PK
  review_id BIGINT FK → Review  ON DELETE CASCADE
  position  INT        -- index in the task's criteria list
  met       BOOLEAN
  UNIQUE (review_id, position)

XpEvent                        -- table xp_event; ledger, one row per award
  id                BIGINT PK
  player_profile_id BIGINT FK → PlayerProfile
  task_id           BIGINT FK → Task
  amount            INT
  reason            VARCHAR    -- TASK_APPROVED
  created_at        TIMESTAMP  -- UTC
  UNIQUE (task_id, reason)     -- makes awarding idempotent

SkillProfile
  id                  BIGINT PK
  user_id             BIGINT FK → User
  strengths           JSONB
  weak_points         JSONB
  improvement_signals JSONB
  updated_at          TIMESTAMP
```

Database migrations: Flyway scripts in `src/main/resources/db/migration/` named `V{n}__{description}.sql`.

---

## AI Integration Pattern

The AI is replaceable: the domain never knows which provider runs (owner requirement, Phase 5).

- **Ports in the domain.** Each domain package defines its AI port with our own types only (`task.TaskAiPort`, `review.ReviewAiPort`). A port returns `Optional.empty()` instead of throwing, so the caller always has a fallback (seed tasks).
- **Adapters in `ai.<provider>`.** `ai.stub` and `ai.ollama`. Adapters are `@Typed` to their own class, so they are not port beans themselves.
- **One switch.** `AiProviders` produces every port from `codingtycoon.ai.provider` (env `AI_PROVIDER`, default `stub`). One image runs everywhere; an unknown value fails at startup. A new provider is a package, an `AiProvider` value, a `case` in `AiProviders` and passing the contract test.
- **Guards.** `AiBoundaryTest` fails the build if LangChain4j types appear outside `ai/ollama`. `TaskAiPortContract` and `ReviewAiPortContract` are the behaviour every adapter must pass (a complete result that fits the request, or empty, never an exception). `ReviewQueueContract` does the same for `ReviewQueue` adapters.
- **Reviewer.** `OllamaReviewAdapter` fills `prompts/code-reviewer.txt` in one pass (text in the player's code is never taken as a placeholder) with the ticket, the criteria by position, the originals, the pushed files with line numbers, and `review/code-review-guidelines.md`, which `ReviewService` adds to every `ReviewRequest` so any provider gets the same rules. The answer's JSON shape is checked by the adapter (verdict, severities, one result per criterion position) and its fit to the push by the worker (`ReviewResultValidator`). Fault tolerance is a programmatic `TypedGuard` so its timeout is `codingtycoon.review.timeout`, the same value the worker applies; only an unreachable server is retried, and there is no circuit breaker because the queue's backoff already spaces calls. A prompt over the context budget (`model-options.num-ctx` minus `num-predict`, at 3 characters per token) is never sent.
- **Evals.** `backend/evals/review/` holds cases on seed tasks with an expected verdict; `evals/review/run.sh` runs them through the configured `ReviewAiPort` (`AI_PROVIDER=ollama evals/review/run.sh`). By hand only; CI skips `ReviewEvals`.
- **Slow calls stay outside transactions.** `TaskService.generateTask` reads and saves in two short transactions (`shared.Transactions`) with the model call between them.
- **Fault tolerance in the adapter.** `OllamaTaskAdapter.generate` has a timeout (`AI_TASK_TIMEOUT_SECONDS`, default 50, under nginx's 60 s), retries only `AiUnavailableException`, a circuit breaker and a fallback to empty. Override any of them with the MicroProfile keys, e.g. `dev.codingtycoon.ai.ollama.OllamaTaskAdapter/generate/Timeout/value`.
- **Ollama config.** `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OLLAMA_NUM_CTX` (context, 8192 tokens), `OLLAMA_NUM_PREDICT` (answer cap, 1024), `OLLAMA_CLIENT_TIMEOUT` (HTTP client, 10 min), JSON output mode, request/response logging in `%dev` only, Dev Services off.

Prompt templates live in `src/main/resources/prompts/` as `.txt` files, provider-agnostic.

**Testing AI services:** Inject a mock of the port interface — never call real Ollama in tests.

```java
@InjectMock
ReviewAiPort reviewAiPort;

when(reviewAiPort.review(any())).thenReturn(Optional.of(mockResult));
```

**Mocking convention:** use Mockito (`quarkus-junit-mockito`, version from the Quarkus BOM), not hand-written fakes. In a `@QuarkusTest`, use `@InjectMock` to replace a bean. In a plain unit test, use `Mockito.mock(...)`.

**Coverage:** `./mvnw verify` writes `target/jacoco-report`, covering both `@QuarkusTest` and plain unit tests, and fails if any package is under 80% lines or 80% branches. Data accumulates between runs, so use `./mvnw clean verify` for exact numbers.

---

## Authentication & Authorisation

- Auth0 issues JWTs (RS256) with `sub` claim as the user identifier
- Quarkus OIDC fetches the JWKS automatically from `https://{AUTH0_DOMAIN}/.well-known/jwks.json`
- All `/api/*` endpoints (except `/api/health`) require a valid Bearer token
- The backend is an OIDC `service` app: it only validates Bearer tokens, and `quarkus.oidc.token.audience` checks the audience. Don't set `quarkus.oidc.client-id`: Quarkus 4 reads a URL client id (like the Auth0 audience) as a Client ID Metadata Document and refuses to start
- Use `@Authenticated` on resource classes; `@PermitAll` to explicitly open an endpoint
- Inject the JWT with `@Inject JsonWebToken jwt` — use `jwt.getSubject()` as the user identifier
- The email comes from the custom claim `https://codingtycoon.dev/email`, which an Auth0 Post-Login Action adds to the access token (`docs/STAGING_DEPLOY.md`). Access tokens have no plain `email` claim. Without the Action, `users.email` stays `null`
- CORS is configured for `http://localhost:5173` in dev mode
- Tests keep OIDC enabled against a local stub server (`OidcWiremockTestResource`). `OidcTokenValidationTest` covers real token validation; other tests inject an identity with `@TestSecurity` + `@OidcSecurity`

---

## Error Handling

Exception mappers in `dev.codingtycoon.exception`:

| Exception | HTTP Status |
|---|---|
| `ConstraintViolationException` | 422 |
| `NotFoundException` | 404 |
| `UnauthorizedException` | 401 |
| Other `WebApplicationException` (e.g. `NotAllowedException`) | its own status (e.g. 405) |
| `RuntimeException` (fallback) | 500 |

All mappers emit the standard error JSON format. Log unexpected errors at `ERROR` level with full stack traces.

---

## Database Migrations

- Tool: Flyway (included via Quarkus extension)
- Location: `src/main/resources/db/migration/`
- Naming: `V{n}__{description}.sql` (e.g. `V1__create_user_table.sql`)
- Dev and test modes: `quarkus.hibernate-orm.schema-management.strategy=none` + Flyway runs on Dev Services PostgreSQL. Tests use `postgres:16` (same major version as `docker-compose.yml`), so Docker must be running. `SchemaValidationTest` boots with `validate` to catch entity/migration drift.
- Prod mode: `quarkus.hibernate-orm.schema-management.strategy=validate` + Flyway runs on startup

### Reserved Versions

Phases worked in parallel reserve their version numbers up front so branches don't collide. Never edit a migration that has already been deployed; add a new one instead.

| Version | File | Task | Status |
|---|---|---|---|
| V1–V6 | user, topics, player profile, profile topics, topic seed, tasks | Phases 1–2 | Applied |
| V7 | `V7__add_task_codebase_scope.sql` | P3-03 | Merged (PR #17) |
| V8 | `V8__create_xp_event_table.sql` | P7-03 | Added in Phase 7 (PR #16) |
| V9 | `V9__one_active_task_per_player.sql` | [Trello](https://trello.com/c/3Fdjmel6) | Removes duplicate active tasks, keeping the newest |
| V10 | `V10__create_submissions.sql` | P4-02 | Submissions and their files |
| V11 | `V11__create_reviews.sql` | P5-02 | Reviews (also the review queue), their comments and criteria |

Flyway rejects out-of-order versions by default. **V7 must be merged to `dev` before V8.** If P7-03 is ready first, merge P3-03's migration on its own first. Don't create placeholder files: once Flyway applies a migration, editing it fails checksum validation on the next startup.

---

## Observability

- `quarkus-opentelemetry` exports HTTP traces, ordinary application logs, and metrics via OTLP HTTP/protobuf; logs and metrics are enabled at build time (Quarkus 4.0.1).
- Service identity: `OTEL_SERVICE_NAME` (default `coding-tycoon-backend`); resource `deployment.environment` from `DEPLOYMENT_ENVIRONMENT`.
- Endpoint: `OTEL_EXPORTER_OTLP_ENDPOINT`, default `http://127.0.0.1:4318` for host execution; Compose supplies `http://lgtm:4318` on its existing default network.
- Stdout logging remains enabled. The test profile disables the telemetry SDK.
- Local LGTM stores telemetry in `lgtm-data:/data`; Grafana requires credentials and all published telemetry ports bind to loopback. See [operating notes](../observability/README.md).
- Browser telemetry is deferred; React/Vite is unchanged.
- Importable Grafana starter dashboard: [`coding-tycoon-backend.json`](../observability/dashboards/coding-tycoon-backend.json), covering HTTP rates/latency, JVM memory/GC, logs, and traces with service/environment filters. Import instructions and metric assumptions are in the [operating notes](../observability/README.md#import-the-starter-dashboard).
- Structured log records via JBoss LogManager (Quarkus default)
- Log levels: `INFO` globally, `DEBUG` for `dev.codingtycoon.*`
- Health endpoints: `/q/health` (SmallRye aggregated), `/api/health` (custom)
- Log AI requests/responses in dev mode (`quarkus.langchain4j.ollama.log-requests=true`)
- Do not log JWT payloads or user code submissions at `DEBUG` in production
