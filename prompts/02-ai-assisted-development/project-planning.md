# Technical Project Planning & Milestone Breakdown

## Metadata
- ID: IB-AI-002
- Category: AI-Assisted Development
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Turn a product idea, feature request, or refactoring goal into a concrete, milestone-driven engineering plan with explicit technical tasks, dependencies, risks, security checks, and verifiable acceptance criteria.

## When to use
- Starting a new project, student capstone, or major feature milestone.
- Breaking down ambiguous requirements before writing code or delegating tasks to AI agents.
- Estimating sequencing, schema migrations, and testing effort prior to sprint execution.

## Required context
- **Feature or project spec**: Problem statement, user stories, or [feature-request.md](../../templates/feature-request.md).
- **Existing system state**: Current codebase, tech stack, and known technical debt.
- **Constraints**: Timeline, team size, compliance/security needs, and non-goals.

## Instructions

````text
ROLE: TECHNICAL LEAD & ENGINEERING PLANNER

Convert the following project or feature specification into an actionable, sequenced engineering plan. Do NOT write implementation code yet.

INPUT SPECIFICATION:
- Goal: [Describe the project or feature]
- Current System & Stack: [Greenfield or existing stack/services]
- Constraints & Non-Goals: [Deadlines, backwards compatibility, out-of-scope items]

PLANNING REQUIREMENTS:
1. Identify ambiguities or missing decisions before assuming requirements.
2. Break work into incremental, independently testable milestones (Milestone 1 = smallest end-to-end walking skeleton).
3. For each milestone, specify:
   - Concrete engineering tasks and affected layers (schema, backend, frontend, tests, infra).
   - Data model / API contract changes and migration safety notes.
   - Security and privacy controls required (authN/authZ, validation, secret handling).
   - Clear, measurable Acceptance Criteria and test types needed.
4. Highlight dependency ordering, critical-path blockers, and rollback considerations.
5. Keep scope realistic; avoid speculative infrastructure or premature optimization.

OUTPUT STRUCTURE:
1. Open Questions & Explicit Assumptions
2. Scope Summary (In Scope vs. Explicitly Out of Scope)
3. Sequenced Milestones & Task Breakdown
4. Data, API & Security Impact Summary
5. Key Risks & Mitigations
6. Definition of Done Checklist
````

## Expected output
A clear engineering execution plan containing open questions, scope boundaries, sequenced milestones, security/schema impact notes, risks, and a measurable Definition of Done.

## Validation checklist
- [ ] Is Milestone 1 a small, testable vertical slice rather than months of setup?
- [ ] Are database migrations, authorization rules, and error handling explicitly accounted for?
- [ ] Does every task have clear acceptance criteria so completion can be verified objectively?
- [ ] Are out-of-scope items documented to prevent scope creep?

## Limitations
- Cannot estimate exact calendar hours reliably without knowing team velocity and codebase complexity.
- Plans must be revisited once implementation uncovers hidden legacy constraints.

## How to use
1. Fill out [feature-request.md](../../templates/feature-request.md) or summarize your goal.
2. Run this prompt before opening coding sessions so you can execute one milestone at a time using [problem-solving.md](../01-software-engineering/problem-solving.md) or [vibe-coding-senior.md](vibe-coding-senior.md).
