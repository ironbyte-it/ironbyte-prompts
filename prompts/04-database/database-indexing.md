# Database Indexing Strategy & Audit

## Metadata
- ID: IB-DB-002
- Category: Database Engineering
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design high-value database indexes aligned with actual query predicates, joins, and sort orders while eliminating redundant or low-selectivity indexes that bloat storage and slow down writes.

## When to use
- Auditing slow `WHERE`, `JOIN`, `ORDER BY`, or `GROUP BY` queries.
- Cleaning up over-indexed tables experiencing slow `INSERT`/`UPDATE`/`DELETE` throughput.
- Planning composite, partial, or covering indexes on growing tables.

## Required context
- **Database engine & version**: e.g., PostgreSQL 16, MySQL 8 (InnoDB).
- **Table definitions**: Columns, data types, existing indexes, approximate row counts.
- **Actual workload**: Critical `SELECT` queries (with frequency) and write intensity (`INSERT`/`UPDATE` rate).
- **Execution plans**: `EXPLAIN` / `EXPLAIN ANALYZE` output if available.

## Instructions

````text
ROLE: DATABASE PERFORMANCE & INDEXING SPECIALIST

Analyze the provided table schema, existing indexes, and query workload to recommend a minimal, high-impact indexing strategy.

WORKLOAD CONTEXT:
- Database Engine: [e.g., PostgreSQL 16 / MySQL 8]
- Table Definitions & Existing Indexes:
[Paste CREATE TABLE + existing CREATE INDEX statements + approx. row counts]
- Top Queries & Write Profile:
[Paste critical SELECT/UPDATE/DELETE queries and relative read vs. write ratio]
- EXPLAIN Plans (if available):
[Paste sanitized EXPLAIN / EXPLAIN ANALYZE output]

INDEXING RULES:
1. Base Every Index on Verified Query Patterns—never add speculative indexes "just in case."
2. Composite Index Column Ordering:
   - Order equality predicates first, then sort/range columns (`ESR` rule: Equality -> Sort -> Range), adjusted for column selectivity.
3. Eliminate Redundancy:
   - Identify duplicate indexes or left-prefix overlaps (e.g., `(a)` is usually redundant when `(a, b)` already exists, unless unique constraints differ).
4. Evaluate Write & Storage Cost:
   - Warn about index bloat on write-heavy tables and low-selectivity columns (e.g., booleans without partial-index `WHERE` clauses).
5. Consider Engine Features Where Helpful:
   - Partial indexes (`WHERE deleted_at IS NULL`), covering indexes (`INCLUDE`), or concurrent creation (`CREATE INDEX CONCURRENTLY`) to avoid production write locks.
6. Verify Foreign Keys:
   - Check whether unindexed foreign key columns cause slow parent deletes or joins.

OUTPUT:
1. Index-by-Index Audit (Keep / Drop / Modify, with reasoning)
2. Recommended New or Updated Indexes (exact DDL + which query each accelerates)
3. Composite Column Order & Trade-off Explanation
4. Safe Rollout & Measurement Plan (how to verify before/after with EXPLAIN ANALYZE)
````

## Expected output
An index audit identifying redundant indexes to drop, exact DDL for recommended indexes with ESR column-order rationale, write-amplification trade-offs, and a lock-safe rollout/measurement plan.

## Validation checklist
- [ ] Every recommended index maps directly to a provided query or foreign-key constraint.
- [ ] Redundant left-prefix or duplicate indexes were checked and flagged.
- [ ] Production index creation uses non-blocking options (`CONCURRENTLY` / online DDL) where supported.
- [ ] `EXPLAIN ANALYZE` was run on realistic data volume before and after to verify plan improvement.

## Limitations
- Query planners depend on table statistics, row counts, and data skew; small local test tables often choose sequential scans even when an index is optimal for production scale.

## How to use
1. Export your `CREATE TABLE` DDL, existing indexes, and top slow queries.
2. Run `EXPLAIN (ANALYZE, BUFFERS)` (or your DB's equivalent) on a staging/anonymized dataset and include it.
3. Apply changes one index at a time and measure both query latency and write overhead.
