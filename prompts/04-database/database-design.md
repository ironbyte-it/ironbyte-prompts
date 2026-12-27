# Relational Database Schema & Migration Design

## Metadata
- ID: IB-DB-001
- Category: Database Engineering
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design a clean, normalized, integrity-enforced relational database schema and safe, reversible migration plan tailored to real application access patterns and data privacy requirements.

## When to use
- Designing a new database schema from domain requirements.
- Reviewing an existing schema or ORM migration before applying it to staging or production.
- Resolving data integrity issues such as orphan rows, missing constraints, or unsafe deletes.

## Required context
- **Database engine**: e.g., PostgreSQL 16, MySQL 8, SQLite.
- **Domain entities & relationships**: Core objects, cardinality, and lifecycle rules (retention/deletion).
- **Primary query patterns**: Top reads, writes, uniqueness rules, and multi-tenant boundaries.
- **Existing schema/migrations**: Current DDL or ORM models (if modifying an existing database).

## Instructions

````text
ROLE: SENIOR DATABASE ENGINEER & DATA ARCHITECT

Design or review the following relational database schema and migration strategy.

INPUTS:
- Database Engine & ORM/Migration Tool: [e.g., PostgreSQL 16 + Alembic / Prisma / Flyway]
- Domain Requirements & Access Patterns: [Describe entities, relationships, top queries, scale]
- Existing Schema / Proposed DDL (if any):
[Paste current tables, constraints, or ORM models]

DESIGN & REVIEW PRINCIPLES:
1. Data Integrity First:
   - Explicit primary keys, foreign keys (`ON DELETE` behavior justified), `NOT NULL`, `UNIQUE`, and `CHECK` constraints.
   - Appropriate data types (avoid storing money in floats, dates as raw strings, or blobs in relational hot tables without reason).
2. Normalization vs. Practical Access:
   - Normalize cleanly (typically 3NF) before considering selective denormalization; justify any denormalized field with a concrete read bottleneck.
3. Multi-Tenancy, Concurrency & Idempotency:
   - Enforce tenant/ownership keys, uniqueness constraints against duplicate submissions, and optimistic locking or transactional boundaries where races exist.
4. Safe Migrations & Backwards Compatibility:
   - Provide version-controlled, reversible migrations.
   - Flag locking/downtime risks on large tables (e.g., adding non-null columns without defaults, rewriting huge tables, `CREATE INDEX CONCURRENTLY` where supported).
   - Never recommend dropping/modifying production data without explicit authorization and backup verification.
5. Privacy & Minimal Exposure:
   - Avoid storing unnecessary PII; separate sensitive credentials/tokens; note retention/deletion cascades.

DELIVERABLE FORMAT:
1. Clarifying Questions & Assumptions
2. Entity-Relationship Summary
3. SQL DDL / Schema Definition (with constraints & comments on key choices)
4. Expected Query Pattern Alignment (how primary reads/writes map to keys)
5. Migration Plan & Rollback Strategy (including table-lock safety)
````

## Expected output
A complete, constraint-backed SQL DDL or ORM schema proposal with justified data types, foreign-key actions, privacy notes, and a reversible, lock-aware migration plan.

## Validation checklist
- [ ] Every table has a primary key, explicit foreign keys, and appropriate `NOT NULL` / `UNIQUE` constraints.
- [ ] Monetary values use integer minor units or fixed-precision `DECIMAL`/`NUMERIC`, never floating point.
- [ ] Timestamps include timezone awareness (`TIMESTAMPTZ` in PostgreSQL or UTC convention).
- [ ] Migration has a tested `down`/rollback path and avoids long table locks on existing production tables.

## Limitations
- Index choices in initial schema design are educated estimates; revisit them using real `EXPLAIN` plans once production-like data volume exists.

## How to use
1. List your entities, key queries, and any existing tables in the `INPUTS` block.
2. Review the generated DDL carefully and test both `upgrade` and `downgrade` migrations in a local/staging database before merging.
