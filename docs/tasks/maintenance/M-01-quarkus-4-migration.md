# M-01 — Migrate to Quarkus 4 and quarkus-langchain4j 2.0

**Status:** 🟡 In review
**Trello:** https://trello.com/c/8QKjDsSf
**Replaces:** Dependabot PRs #62 (`quarkus-langchain4j-ollama` 2.0.0) and #63 (Quarkus 4.0.1). Neither builds alone, so they move together.

---

## Scope

- `quarkus.platform.version` 3.40.1.1 → 4.0.1, `quarkus-langchain4j-ollama` 1.13.4 → 2.0.0.
- Fix what the bump breaks in the backend build, tests and config.
- Side fix from the same review: CI tests the frontend on Node 22 while the image runs Node 24.

## What touched us

| Change | Fix |
|---|---|
| `quarkus-junit5` / `quarkus-junit5-mockito` renamed (no version in the 4.0 BOM) | `quarkus-junit` / `quarkus-junit-mockito` |
| Quarkus 4 ships Jackson 3 (`tools.jackson`): no `com.fasterxml…ObjectMapper` bean, so every `@QuarkusTest` failed to boot | `OllamaTaskAdapter`, `OllamaReviewAdapter` and their tests use `tools.jackson.databind`, `asString()`, and catch the unchecked `JacksonException`. Annotations stay `com.fasterxml.jackson.annotation` |
| Hibernate ORM 7 maps a unique-index violation to `EntityExistsException` | `TaskConcurrencyTest` asserts `PersistenceException` (the database rejects it, whatever the subtype) |
| `quarkus.hibernate-orm.database.generation` renamed — silently ignored, so `SchemaValidationTest` stopped validating | `quarkus.hibernate-orm.schema-management.strategy` (properties and test) |
| `quarkus.langchain4j.ollama.chat-model.num-ctx` moved — silently ignored, so `OLLAMA_NUM_CTX` did nothing | `chat-model.model-options.num-ctx` (properties and `OllamaReviewAdapter`) |

Checked and unchanged: SmallRye Fault Tolerance, scheduler, OIDC, Flyway, JaCoCo, the `ChatModel` API.

## Risks

- Config renames fail silently (a warning only). Watch staging startup logs for `Unrecognized configuration property`.
- Model behaviour may differ under langchain4j 2.x: run the review evals.

## Done when

- [x] `./mvnw clean verify` green, 80% JaCoCo gate met, no unrecognized-config warnings.
- [x] CI frontend on Node 24; Dependabot ignores `@types/node` majors.
- [ ] Review evals (`AI_PROVIDER=ollama evals/review/run.sh`) no worse than the recorded qwen2.5-coder:7b results. Needs a host with Ollama.
- [ ] Staging smoke checks: login, task generation, push → review → XP.
- [ ] #62 and #63 closed after merge.
