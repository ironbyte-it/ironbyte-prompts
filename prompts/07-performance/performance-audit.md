# End-to-End Application Performance Audit

## Metadata
- ID: IB-PERF-002
- Category: Performance
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Conduct a structured, evidence-based performance audit across backend endpoints, database queries, external network calls, caching, concurrency, and frontend payloads to pinpoint the highest-leverage latency and throughput fixes.

## When to use
- Investigating slow API endpoints, sluggish pages, or degrading response times under moderate load.
- Prioritizing performance work before adding expensive hardware or caching layers.

## Required context
- **Slow workflow / endpoint**: Route, user action, or background job.
- **Latency/throughput data**: Observed p50/p95/p99 latency, DB query counts, waterfall/trace breakdown.
- **Relevant code**: Controller, service, queries, external HTTP calls, or frontend bundle/render code.

## Instructions

````text
ROLE: STAFF PERFORMANCE ENGINEER

Audit the slow endpoint or workflow below to find the dominant latency bottlenecks and recommend high-ROI, low-complexity fixes.

AUDIT INPUTS:
- Stack: [Backend, DB, Cache, Frontend]
- Observed Performance Metrics: [e.g., p95 latency 1.8s, 42 SQL queries/request, 3MB JSON payload]
- Relevant Code & Queries:
[Paste route/service/query/frontend code]

SYSTEMATIC AUDIT CHECKLIST:
1. Database & Data Access:
   - N+1 queries, missing indexes, unpaginated queries, `SELECT *`, redundant round trips.
2. Network & External Calls:
   - Sequential external HTTP calls that could be parallelized (`Promise.all` / `asyncio.gather`) with bounded concurrency and timeouts; missing connection reuse/keep-alive.
3. Payload & Serialization:
   - Over-fetching unused fields, missing compression, massive frontend bundles or unoptimized re-renders.
4. Caching & Computation:
   - Repeated expensive work suitable for simple in-process or HTTP caching (check cache invalidation and auth-leak risks so user-specific data is NEVER leaked across users!).
   - Never recommend Redis/Kafka/CDNs unless workload evidence justifies the operational complexity.
5. Timeouts, Retries & Logging Overhead:
   - Missing timeouts causing thread/connection starvation; synchronous excessive logging in hot paths.

DELIVERABLE:
1. Bottleneck Breakdown (ranked by likely latency impact)
2. Quick Wins vs. Structural Fixes (with security/invalidation checks)
3. Measurement Plan (exact metrics/traces to verify improvement)
````

## Expected output
A ranked bottleneck breakdown separating quick high-ROI wins from structural changes, with explicit cache-security warnings and a concrete before/after measurement plan.

## Validation checklist
- [ ] Every proposed cache explicitly accounts for user/tenant isolation and invalidation.
- [ ] Bounded concurrency and timeouts are configured on external calls.
- [ ] No unnecessary infrastructure (e.g., Redis/Kafka) was added for a problem solvable with a query or index fix.
- [ ] Before/after p50/p95 latency and query counts were measured in staging or benchmarks.

## Limitations
- Latency estimates without distributed traces or `EXPLAIN ANALYZE` are directional hypotheses until measured in a realistic environment.

## How to use
1. Measure where time is spent first (DB vs. external API vs. compute vs. frontend).
2. Run **Instructions** with those numbers and code slices, then validate each change against your baseline trace.
