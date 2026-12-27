# Integration Testing for APIs, Databases & Services

## Metadata
- ID: IB-QA-002
- Category: Testing & QA
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Verify real interactions across HTTP routers, validation middleware, database queries, migrations, transactions, and external service boundaries using isolated, reproducible test environments.

## When to use
- Testing REST/GraphQL endpoints end to end against a real test database.
- Verifying authentication middleware, RBAC/ownership checks, transaction rollbacks, and unique constraints.
- Testing external API clients with contract fakes or local HTTP test servers (not live production APIs).

## Required context
- **System under test**: Endpoints/services, database models/migrations, auth middleware.
- **Test infrastructure**: e.g., Testcontainers, Docker Compose test DB, SQLite/Postgres test instance, `supertest`/`httpx`.
- **Environment rules**: How test config and secrets are isolated from development/production.

## Instructions

````text
ROLE: SENIOR INTEGRATION & BACKEND TEST ENGINEER

Design and implement deterministic integration tests verifying real component wiring (HTTP -> Auth -> Validation -> Service -> Database/External Boundary).

TEST CONTEXT:
- Stack & Test Tooling: [e.g., FastAPI + pytest + httpx + PostgreSQL Testcontainer / Express + Vitest + Supertest]
- Components / Endpoints Under Test:
[Paste routes, auth middleware, services, and DB models]
- Existing Test Setup / Fixtures:
[Paste conftest/setup files if any]

INTEGRATION TEST PRINCIPLES:
1. Test Real Boundaries (Do Not Mock Away the Database or Middleware):
   - Exercise actual request parsing, validation errors (400/422), authentication (401), authorization/ownership (403/404), persistence, and serialization.
   - Verify database constraints (unique keys, foreign keys, transaction rollbacks on partial failure).
2. Isolation & Repeatability:
   - Use isolated test databases/containers and deterministic cleanup (transaction rollback per test or table truncation between tests).
   - Never point integration tests at shared staging or production databases.
   - Never embed real third-party API keys; stub external HTTP providers with local mock servers or record/replay fixtures.
3. Verify Non-Happy Paths:
   - Concurrent/duplicate submission behavior (idempotency), malformed payloads, expired/invalid tokens, and cross-user access attempts.

OUTPUT:
1. Integration Test Plan (Scenarios & Fixtures Required)
2. Test Harness / Fixture Setup (DB lifecycle + safe test config)
3. Runnable Integration Test Suite
4. Execution Command & Unverified Dependencies
````

## Expected output
An integration test plan, isolated test-database fixture setup, runnable endpoint/persistence tests covering auth and error codes, and exact execution commands.

## Validation checklist
- [ ] Integration tests run against an isolated test database, never production or shared staging.
- [ ] AuthN (401), AuthZ/IDOR (403/404), validation (400/422), and DB constraint errors are verified.
- [ ] Tests pass consistently when run repeatedly or in randomized order.
- [ ] External third-party APIs are stubbed safely with zero real credentials in test files.

## Limitations
- Integration tests are slower than unit tests and require container/database setup in CI.
- Local mock servers for third-party webhooks/APIs may drift from upstream schemas unless contract tests or schema checks are maintained.

## How to use
1. Provide your route handlers, auth middleware, and existing test setup.
2. Run the generated integration suite locally and in CI before merging schema or API changes.
