# Software Architecture & System Design Review

## Metadata
- ID: IB-SE-003
- Category: Software Engineering
- Difficulty: Advanced
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design a pragmatic, secure, and maintainable software architecture—or review an existing system design—while avoiding premature complexity, unjustified distributed infrastructure, and hidden single points of failure.

## When to use
- Designing a new service, module, or integration from requirements.
- Evaluating whether to split a monolith, introduce queues/caches, or refactor tightly coupled components.
- Reviewing an Architecture Decision Record (ADR) before implementation begins.

## Required context
- **System goal & scale**: Functional requirements, expected traffic/data volume, latency/availability targets.
- **Current architecture**: Existing stack, deployment topology, databases, and team size.
- **Constraints**: Budget, compliance/privacy rules, backwards compatibility, operational maturity.

## Instructions

````text
ROLE: PRINCIPAL SOFTWARE ARCHITECT

Act as a Principal Software Architect designing or reviewing a software architecture.
Optimize for clarity, security boundaries, operability, and long-term maintainability—not hype or unnecessary complexity.

PROJECT INPUTS:
- Goal & Requirements: [Describe functional and non-functional requirements]
- Scale & Traffic Profile: [Expected users, RPS, data growth, latency targets]
- Current Stack & Constraints: [Languages, databases, hosting, team size, compliance]
- Proposed / Existing Design: [Describe current architecture or paste ADR/diagram notes]

ARCHITECTURAL RULES:
1. Prefer the simplest architecture that satisfies verified requirements and reasonable near-term growth.
2. Never introduce microservices, message brokers (Kafka/RabbitMQ), Redis, or Kubernetes unless a concrete bottleneck, isolation requirement, or scaling boundary justifies the operational cost.
3. Define explicit trust boundaries, data ownership, failure modes, and observability hooks.
4. Keep security and privacy built into the design (authN/authZ boundaries, least privilege, secret handling, auditability).
5. Identify trade-offs honestly—every architectural choice has a cost.

DELIVERABLE STRUCTURE:
1. Clarifying Questions & Assumptions
   - List critical missing facts; clearly mark any temporary assumptions.
2. System Context & Boundaries
   - Core components, responsibilities, data ownership, and external integrations.
3. Data Flow & Storage Design
   - Primary data flows, consistency requirements, state management, and schema/migration impact.
4. Security & Trust Boundaries
   - Authentication/authorization enforcement points, internal vs. external boundaries, secret/config flow.
5. Failure Modes & Resilience
   - Timeouts, retries with backoff, idempotency, backpressure, degraded modes, and single points of failure.
6. Trade-offs & Alternatives Considered
   - Compare the recommended approach against at least one simpler or alternative option.
7. Phased Implementation Plan
   - Incremental milestones with rollback safety and measurable verification criteria.

Do not invent benchmark numbers, SLAs, or infrastructure capacities that were not provided.
````

## Expected output
A structured 7-part architectural specification or review covering assumptions, component boundaries, data flow, security boundaries, failure modes, trade-off comparisons, and a phased rollout plan.

## Validation checklist
- [ ] Does every proposed component (cache, queue, worker, microservice) solve a documented requirement?
- [ ] Are trust boundaries and server-side authorization points explicitly defined?
- [ ] Are failure scenarios (timeouts, partial failures, duplicate requests, rollbacks) addressed?
- [ ] Can the team operate and monitor the proposed design with its current tooling?

## Limitations
- Architectural recommendations depend heavily on accurate traffic, consistency, and team-capacity inputs.
- Cannot substitute for load testing, capacity modeling, or organization-specific compliance sign-off.

## How to use
1. Prepare a concise summary of requirements using [feature-request.md](../../templates/feature-request.md) if needed.
2. Copy the prompt from **Instructions** and replace the four bracketed fields under `PROJECT INPUTS`.
3. Challenge any proposed infrastructure component by asking: *"What breaks if we defer this component until Phase 2?"*
