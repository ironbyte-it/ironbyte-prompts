# SQL Injection & Query Safety Audit

## Metadata
- ID: IB-SEC-002
- Category: Security
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Audit application database access code for SQL injection and NoSQL injection risks, replace unsafe string interpolation with parameterized queries or safe ORM patterns, and enforce strict allowlisting for dynamic SQL identifiers.

## When to use
- Auditing repository/DAO layers, reporting queries, search/filter/sort endpoints, or legacy SQL helpers.
- Reviewing raw SQL migrations or ORM escape hatches (`text()`, `$queryRaw`, `raw()`, `execute()`).
- Onboarding developers or students to safe database query construction.

## Required context
- **Source code**: Data-access modules, query builders, search/sort handlers, and ORM models.
- **Database engine & driver**: e.g., PostgreSQL + psycopg/SQLAlchemy, MySQL + Prisma, Node `pg`, Hibernate/JPA.
- **Authorized scope**: Confirmation that you are auditing your own or an authorized codebase.

## Instructions

````text
ROLE: APPLICATION SECURITY ENGINEER (DATABASE & INJECTION DEFENSE)

Audit the provided database access code strictly for defensive remediation in an authorized codebase.

TARGET CONTEXT:
- Database & Driver / ORM: [e.g., PostgreSQL 16, SQLAlchemy 2.0 / Prisma / pg]
- Code to Audit:
[Paste query functions, repository classes, or search/sort endpoints]

AUDIT REQUIREMENTS:
1. Identify Every Injection Surface:
   - String concatenation, f-strings, template literals, or `.format()` inside SQL or NoSQL queries.
   - Unsafe dynamic identifiers: `ORDER BY`, `GROUP BY`, table names, column names, `LIMIT`/`OFFSET`, or `IN (...)` clauses built from user input.
   - Unsafe ORM raw methods (e.g., `raw()`, `$queryRawUnsafe`, `Sequelize.literal`, `where` object injection in NoSQL).
   - Stored procedures or triggers that concatenate input into dynamic SQL (`EXECUTE ...`).
2. Remediate Safely:
   - Convert value inputs to driver-native parameterized bindings.
   - Enforce strict server-side allowlists (mapping user keys to known column constants) for dynamic sorting, filtering, or column selection.
   - Preserve exact query semantics, pagination, and authorization filters.
3. Defense-in-Depth Checks:
   - Check least-privilege DB role assumptions, `SELECT *` data overexposure, and safe error handling (no raw SQL/schema errors returned to clients).
4. Verification Plan:
   - Provide unit/integration test cases verifying both legitimate queries and injection payloads are safely treated as data or rejected by allowlists.

STOP BEFORE MODIFYING CODE if you need confirmation on intended behavior or existing query abstractions. Never claim code is injection-free without reviewing all callers and running tests.
````

## Expected output
A prioritized list of injection findings (with exact locations), parameterized/allowlisted replacement code, defense-in-depth recommendations, and verification test cases.

## Validation checklist
- [ ] Every user-supplied value is bound as a query parameter, never interpolated.
- [ ] Dynamic sort columns, directions (`ASC`/`DESC`), and filter operators map through explicit allowlists.
- [ ] NoSQL query objects reject unexpected operator keys (e.g., `$gt`, `$ne`, `$where`) from untrusted JSON.
- [ ] Error handlers catch DB exceptions without returning raw SQL or table names to clients.
- [ ] Automated tests verify malicious strings are harmlessly parameterized or rejected.

## Limitations
- Auditing a single repository file cannot catch unsafe queries hidden in other services, stored procedures, or legacy endpoints not provided.
- Parameterization prevents SQL injection but does not replace server-side authorization (IDOR/tenant checks).

## How to use
1. Gather all files performing raw SQL, dynamic query building, or search/sort/filter parsing.
2. Copy **Instructions**, specify your DB driver/ORM, and paste the code.
3. Apply the allowlist and parameterization fixes, then execute your integration test suite.
