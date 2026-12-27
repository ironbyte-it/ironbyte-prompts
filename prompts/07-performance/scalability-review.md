# System Scalability & Bottleneck Review

## Metadata
- ID: IB-PERF-003
- Category: Performance
- Difficulty: Advanced
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Identify architectural limits that prevent an application from scaling cleanly under higher traffic or data growth—focusing on database contention, connection pools, stateful bottlenecks, background queues, and backpressure.

## When to use
- Preparing an application for a major traffic spike, multi-tenant growth, or horizontal scaling.
- Diagnosing failure modes that only appear under concurrency (connection pool exhaustion, deadlocks, queue backlogs, lock contention).

## Required context
- **Current architecture & deployment**: App instances, DB topology, worker processes, caches/queues.
- **Growth target**: Current vs. target RPS, concurrent users, data size, or burst profile.
- **Observed saturation symptoms**: Timeouts, DB CPU 100%, pool exhaustion, memory pressure, lock waits.

## Instructions

````text
ROLE: PRINCIPAL DISTRIBUTED SYSTEMS & SCALABILITY ENGINEER

Evaluate the current system architecture for scalability limits, saturation failure modes, and safe horizontal scaling readiness.

SYSTEM PROFILE:
- Architecture & Infra: [App servers, DB, pools, queues, storage, hosting]
- Current vs. Target Load: [Current RPS / data volume -> Target RPS / burst pattern]
- Known Bottlenecks or Incidents: [Pool exhaustion, slow writes, single-node state, etc.]

SCALABILITY ANALYSIS DIMENSIONS:
1. Stateful Bottlenecks Blocking Horizontal Scaling:
   - In-memory sessions, local disk uploads, single-process cron jobs, or in-process locks that break across multiple replicas.
2. Database & Connection Pool Contention:
   - Pool size math (`instances * pool_size` vs. DB `max_connections`), hot-row lock contention, long-running transactions holding locks, read-heavy load vs. write load.
3. Synchronous vs. Asynchronous Boundaries:
   - Heavy tasks (email, PDF generation, webhooks, AI/RAG ingestion) blocking HTTP request workers; need for bounded queues, idempotent consumers, dead-letter handling, and retry backoff.
4. Backpressure, Rate Limiting & Graceful Degradation:
   - Unbounded queues or thread pools causing cascading OOMs; missing timeouts, circuit breakers, or per-tenant rate limits.
5. Pragmatic Scaling Path:
   - Sequence improvements from simplest/highest-leverage (query/index tuning, pooling, statelessness, read replicas) BEFORE complex distributed infrastructure.

OUTPUT:
1. Top Scalability Limits & Cascading Failure Risks
2. Concrete Remediation Roadmap (Phase 1 Immediate -> Phase 2 Growth -> Phase 3 High Scale)
3. Load-Testing & Saturation Verification Plan (metrics and thresholds to test in staging)
````

## Expected output
A prioritized analysis of horizontal-scaling blockers and saturation risks, a three-phase scaling roadmap avoiding premature infrastructure, and a staging load-test verification plan.

## Validation checklist
- [ ] Total DB connections across all app replicas and workers fit safely under DB `max_connections` (or a connection pooler like PgBouncer is planned).
- [ ] User sessions, uploads, and scheduled jobs work safely across multiple app instances.
- [ ] Background jobs are idempotent and queues enforce bounded retries and dead-letter handling.
- [ ] Staging load tests validate target throughput without pool exhaustion or cascading timeouts.

## Limitations
- Scalability reviews cannot predict exact breaking points without realistic staging load tests (e.g., `k6`, `Locust`, `wrk`) against production-like data sizes.

## How to use
1. Document your current replica count, DB specs/pool settings, and target traffic.
2. Run **Instructions**, address Phase 1 bottlenecks first, and validate capacity with a staged load test before traffic events.
