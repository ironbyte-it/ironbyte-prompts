# Real-World Use Cases

Practical workflows showing how students, solo developers, and engineering teams combine IronByte prompts across common scenarios.

---

## Use Case 1: Onboarding an AI Coding Assistant to an Existing Project

**Goal**: Prevent an IDE coding agent from breaking architecture or introducing insecure shortcuts.

**Recommended Prompt Stack**:
1. Set [security-master-rules.md](../prompts/03-security/security-master-rules.md) as persistent project rules or system instructions.
2. Start major maintenance sessions with [master-senior-engineer.md](../prompts/01-software-engineering/master-senior-engineer.md).
3. Package only the relevant files and constraints using [context-engineering.md](../prompts/02-ai-assisted-development/context-engineering.md).

**Outcome**: The assistant investigates existing services before coding, waits for approval on a technical plan, and delivers tests and verification commands alongside edits.

---

## Use Case 2: Investigating a Production Regression Safely

**Goal**: Diagnose a sudden 500 error or latency spike without blind trial-and-error edits.

**Recommended Prompt Stack**:
1. Document symptoms with [bug-report.md](../templates/bug-report.md).
2. Run [problem-solving.md](../prompts/01-software-engineering/problem-solving.md) or [debugging-with-ai.md](../prompts/02-ai-assisted-development/debugging-with-ai.md).
3. Once fixed, run [unit-testing.md](../prompts/05-testing-qa/unit-testing.md) to lock in a regression test.

---

## Use Case 3: Preparing a Pull Request for Security & Production Readiness

**Goal**: Catch access-control gaps, slow queries, and unsafe container configs before shipping.

**Recommended Prompt Stack**:
1. Audit code changes with [code-review.md](../prompts/01-software-engineering/code-review.md).
2. Inspect auth and endpoints with [api-security.md](../prompts/03-security/api-security.md) and [authentication-authorization.md](../prompts/03-security/authentication-authorization.md).
3. Check deployment files with [docker-review.md](../prompts/06-devops/docker-review.md) and [deployment-checklist.md](../prompts/06-devops/deployment-checklist.md).

---

## Use Case 4: Student Learning & Architecture Practice

**Goal**: Use AI as a mentor to understand trade-offs rather than blindly copying generated code.

**Recommended Prompt Stack**:
1. Draft requirements with [feature-request.md](../templates/feature-request.md).
2. Explore system trade-offs using [architecture-design.md](../prompts/01-software-engineering/architecture-design.md) and [database-design.md](../prompts/04-database/database-design.md).
3. Compare your own implementation against the checklist in [code-review.md](../prompts/01-software-engineering/code-review.md).
