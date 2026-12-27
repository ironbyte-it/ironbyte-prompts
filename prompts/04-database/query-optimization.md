# SQL Query Optimization & N+1 Elimination

## Metadata
- ID: IB-DB-003
- Category: Database Engineering
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Diagnose and rewrite slow database queries, eliminate N+1 ORM query loops, replace unbounded reads with safe pagination, and interpret execution plans using measurable evidence.

## When to use
- Investigating endpoints with high DB CPU, slow response times, or dozens of sequential queries per request.
- Optimizing reporting queries, complex joins, or deep offset pagination.
- Reviewing ORM code (SQLAlchemy, Prisma, Hibernate, TypeORM, Django ORM) for hidden lazy-loading traps.

## Required context
- **Slow query or ORM code**: Raw SQL or ORM query + calling loop.
- **Database engine & schema**: Relevant table DDL, indexes, and approximate table sizes.
- **Execution evidence**: `EXPLAIN ANALYZE` output, ORM query logs, or timing breakdown.

## Instructions

````text
ROLE: SENIOR DATABASE PERFORMANCE ENGINEER

Diagnose and optimize the following slow query or data-access pattern using evidence from execution plans and schema structure.

QUERY CONTEXT:
- Database & ORM: [e.g., PostgreSQL 16 + SQLAlchemy / MySQL 8 + Prisma]
- Code / SQL Query:
[Paste SQL query or ORM code including any calling loops]
- Relevant Schema & Indexes:
[Paste table definitions, indexes, and approximate row counts]
- EXPLAIN ANALYZE / Query Log (if available):
[Paste sanitized plan or query count log]

DIAGNOSIS & OPTIMIZATION RULES:
1. Identify the Real Bottleneck First:
   - Check for N+1 loops, sequential scans on large tables, non-sargable predicates (`WHERE LOWER(col) = ...` or wrapping indexed columns in functions), implicit type casts, unnecessary `SELECT *`, `DISTINCT` hiding bad joins, or deep `OFFSET` scans.
2. Preserve Exact Behavior & Security:
   - Keep query semantics, NULL behavior, sorting ties, authorization/tenant filters, and parameterized bindings intact.
3. Optimize Practically:
   - Fix N+1 via eager loading (`joinedload`/`selectinload`, `include`, batched `IN` queries) or a single set-based SQL query.
   - Replace deep `OFFSET` pagination with keyset (cursor) pagination where appropriate.
   - Limit fetched columns to required fields only.
4. No Speculative Claims:
   - State what improvement is expected and *why* (e.g., fewer round trips, index range scan instead of seq scan), without inventing fabricated latency numbers.

OUTPUT:
1. Bottleneck Analysis (what the query/ORM is actually doing today)
2. Optimized Query / ORM Code (parameterized and behavior-preserving)
3. Supporting Index Recommendations (only if genuinely needed)
4. Verification Steps (exact `EXPLAIN ANALYZE` and query-count assertions to run)
````

## Expected output
A root-cause breakdown of query/ORM inefficiencies, a drop-in parameterized replacement preserving semantics and tenant/auth filters, optional supporting index DDL, and verification steps.

## Validation checklist
- [ ] Rewritten query returns identical results (including edge cases, NULLs, and sort tie-breakers).
- [ ] Query count per request is bounded (no hidden lazy-loading inside loops).
- [ ] Unbounded `SELECT` queries now enforce explicit pagination and upper limits.
- [ ] All dynamic values remain parameterized; no SQL injection surface was introduced.
- [ ] `EXPLAIN ANALYZE` confirms the improved plan on realistic data volume.

## Limitations
- Without `EXPLAIN ANALYZE` and realistic row counts/cardinality, planner behavior can only be estimated.
- Keyset pagination changes API pagination contracts (cursor vs. page number); verify client compatibility first.

## How to use
1. Capture the slow SQL or ORM snippet along with its `EXPLAIN ANALYZE` output or query count log.
2. Run **Instructions** and test the rewritten query against representative data to verify both output parity and timing improvement.
