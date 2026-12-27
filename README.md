# IronByte Prompts

**IronByte ⚡ — Learn. Build. Secure. Innovate.**

An open-source AI Prompt Engineering Library built for developers, software engineers, students, and technology enthusiasts.

> **"Don't let AI replace your engineering skills. Use AI to strengthen them."**

---

## Project Description

**IronByte Prompts** is a structured, security-first collection of reusable AI engineering prompts, review checklists, documentation guides, and output templates. Instead of one-line shortcuts that produce fragile or insecure code, every prompt in this library enforces disciplined engineering habits: root-cause investigation before editing, explicit human approval gates, defense-in-depth security, database integrity, and real test verification.

## Mission & Philosophy

AI coding assistants accelerate software delivery, but speed without engineering rigor creates technical debt and security vulnerabilities. IronByte Prompts is built around five core principles:

1. **Engineering judgment stays with the human** — AI proposes, investigates, and drafts; engineers review, approve, and verify.
2. **Security over convenience** — Never hardcode secrets, skip validation, or disable security checks to make a build pass.
3. **Evidence over guesswork** — Never claim code works or tests passed without executing them.
4. **Simplicity and maintainability** — Avoid premature abstractions, bloated dependencies, and unrequested rewrites.
5. **Accessible to learners and pros alike** — Every prompt explains *when* to use it, *what context* it needs, and *how* to validate the output.

---

## Table of Contents

- [Prompt Categories](#prompt-categories)
- [Documentation, Templates & Examples](#documentation-templates--examples)
- [Quick Start](#quick-start)
- [How to Use Prompts](#how-to-use-prompts)
- [Supported AI Assistants](#supported-ai-assistants)
- [Quality & Security Principles](#quality--security-principles)
- [Contributing](#contributing)
- [Project Roadmap](#project-roadmap)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Prompt Categories

### 01. Software Engineering (`prompts/01-software-engineering/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-SE-001` | [Master Prompt — Senior Software Engineer & Architect](prompts/01-software-engineering/master-senior-engineer.md) | Advanced | Full-session engineering partner with investigation, approval gate, security, DB, QA, and 10-point final report. |
| `IB-SE-002` | [Structured Problem-Solving & Bug Resolution](prompts/01-software-engineering/problem-solving.md) | Beginner | Five-phase workflow for diagnosing and fixing a specific defect or task safely. |
| `IB-SE-003` | [Software Architecture & System Design Review](prompts/01-software-engineering/architecture-design.md) | Advanced | Pragmatic architecture design and ADR review with trust boundaries and failure modes. |
| `IB-SE-004` | [Senior Code Review & PR Audit](prompts/01-software-engineering/code-review.md) | Intermediate | Prioritized PR/diff review covering correctness, security, data integrity, and test gaps. |

### 02. AI-Assisted Development (`prompts/02-ai-assisted-development/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-AI-001` | [Disciplined Vibe Coding — Senior Engineering Guardrails](prompts/02-ai-assisted-development/vibe-coding-senior.md) | Intermediate | Fast vertical-slice iteration without sacrificing validation, auth, or test discipline. |
| `IB-AI-002` | [Technical Project Planning & Milestone Breakdown](prompts/02-ai-assisted-development/project-planning.md) | Intermediate | Convert product specs into sequenced, testable milestones and risk plans. |
| `IB-AI-003` | [Context Engineering for AI Coding Agents](prompts/02-ai-assisted-development/context-engineering.md) | Intermediate | Distill files, schemas, and sanitized logs into a crisp, high-signal context pack. |
| `IB-AI-004` | [Hypothesis-Driven Debugging with AI](prompts/02-ai-assisted-development/debugging-with-ai.md) | Intermediate | Replace blind trial-and-error edits with falsifiable root-cause hypotheses. |

### 03. Security (`prompts/03-security/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-SEC-001` | [Security & Anti-Hardcoding Master Rules](prompts/03-security/security-master-rules.md) | Advanced | Comprehensive 20-section engineering, OWASP, privacy, and agent-safety policy. |
| `IB-SEC-002` | [SQL Injection & Query Safety Audit](prompts/03-security/sql-injection-prevention.md) | Intermediate | Detect string interpolation and dynamic identifier risks; enforce parameterization and allowlists. |
| `IB-SEC-003` | [API Security & OWASP API Audit](prompts/03-security/api-security.md) | Intermediate | Audit endpoints for BOLA/IDOR, DTO validation, rate limits, SSRF, CORS, and safe errors. |
| `IB-SEC-004` | [Authentication & Authorization Architecture Review](prompts/03-security/authentication-authorization.md) | Advanced | Verify password hashing, JWT/session lifecycle, OAuth2/OIDC, RBAC, and tenant isolation. |
| `IB-SEC-005` | [Secrets Management & Configuration Hygiene](prompts/03-security/secrets-management.md) | Beginner | Eliminate hardcoded secrets while distinguishing real secrets from legitimate constants. |

### 04. Database Engineering (`prompts/04-database/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-DB-001` | [Relational Database Schema & Migration Design](prompts/04-database/database-design.md) | Intermediate | Design normalized schemas, integrity constraints, and reversible, lock-aware migrations. |
| `IB-DB-002` | [Database Indexing Strategy & Audit](prompts/04-database/database-indexing.md) | Intermediate | Align composite/partial indexes with real query patterns while pruning redundant write overhead. |
| `IB-DB-003` | [SQL Query Optimization & N+1 Elimination](prompts/04-database/query-optimization.md) | Intermediate | Fix N+1 ORM loops, deep offset scans, and slow queries using `EXPLAIN ANALYZE` evidence. |

### 05. Testing & QA (`prompts/05-testing-qa/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-QA-001` | [Unit Testing & Edge-Case Coverage](prompts/05-testing-qa/unit-testing.md) | Beginner | Build deterministic unit tests for happy paths, boundary values, errors, and permissions. |
| `IB-QA-002` | [Integration Testing for APIs, Databases & Services](prompts/05-testing-qa/integration-testing.md) | Intermediate | Verify HTTP, auth, validation, and real database transactions in isolated test environments. |
| `IB-QA-003` | [End-to-End (E2E) Testing & Flake Prevention](prompts/05-testing-qa/e2e-testing.md) | Intermediate | Create resilient Playwright/Cypress user-journey tests without brittle selectors or `sleep()`. |
| `IB-QA-004` | [Authorized Security Testing & Verification Suite](prompts/05-testing-qa/security-testing.md) | Advanced | Build automated negative security tests (auth bypass, IDOR, injection, upload validation) for authorized targets. |

### 06. DevOps (`prompts/06-devops/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-OPS-001` | [Dockerfile & Container Security Review](prompts/06-devops/docker-review.md) | Intermediate | Enforce non-root users, multi-stage minimal images, pinned tags, and secret-free layers. |
| `IB-OPS-002` | [CI/CD Pipeline Security & Reliability Review](prompts/06-devops/ci-cd-review.md) | Intermediate | Lock down workflow permissions, action pinning, secret handling, and quality/security gates. |
| `IB-OPS-003` | [Production Deployment Readiness Checklist](prompts/06-devops/deployment-checklist.md) | Intermediate | Pre-launch go/no-go validation, config checks, smoke tests, and rollback procedures. |

### 07. Performance (`prompts/07-performance/`)

| ID | Prompt | Difficulty | Purpose |
| :--- | :--- | :--- | :--- |
| `IB-PERF-001` | [CPU & Memory Optimization (Profiling-Guided)](prompts/07-performance/cpu-memory-optimization.md) | Advanced | Resolve verified CPU hotspots, memory leaks, and event-loop blocking from profiler data. |
| `IB-PERF-002` | [End-to-End Application Performance Audit](prompts/07-performance/performance-audit.md) | Intermediate | Diagnose latency across DB, external HTTP, payload size, and safe caching. |
| `IB-PERF-003` | [System Scalability & Bottleneck Review](prompts/07-performance/scalability-review.md) | Advanced | Identify pool exhaustion, stateful scaling blockers, and backpressure gaps before traffic spikes. |

---

## Documentation, Templates & Examples

- **Documentation (`docs/`)**
  - [Getting Started](docs/getting-started.md) — First steps, context prep, and verification workflow.
  - [Prompt Writing Guide](docs/prompt-writing-guide.md) — Best practices for authoring clear, deterministic prompts.
  - [Prompt & Security Standards](docs/prompt-standards.md) — Official schema and mandatory engineering/security rules.
  - [FAQ](docs/faq.md) — Common questions about approval gates, tool support, and security scope.
- **Templates (`templates/`)**
  - [Bug Report Template](templates/bug-report.md)
  - [Feature Request & Spec Template](templates/feature-request.md)
  - [Code Review Report Template](templates/code-review-report.md)
  - [Security Audit Report Template](templates/security-audit-report.md)
- **Examples (`examples/`)**
  - [Before & After Code Examples](examples/before-after-code.md)
  - [Real-World Use Cases](examples/real-world-use-cases.md)
  - [Prompt Execution Examples](examples/prompt-execution-examples.md)

---

## Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/ironbyte-it/ironbyte-prompts.git
   cd ironbyte-prompts
   ```
2. **Pick a prompt** that matches your task (for example, [`problem-solving.md`](prompts/01-software-engineering/problem-solving.md) for a bug fix or [`security-master-rules.md`](prompts/03-security/security-master-rules.md) for persistent project rules).
3. **Prepare sanitized context**: Gather the relevant files, stack details, and sanitized logs (never paste real passwords, API keys, or production PII).
4. **Copy the `## Instructions` block**, fill in any `[PLACEHOLDER]` fields, and run it in your AI assistant.
5. **Review before approving edits**, then run the **Validation checklist** and your local test/lint commands.

---

## How to Use Prompts

- **Chat Assistants (Web/Desktop)**: Paste the prompt's `## Instructions` text along with your code snippets and logs. Read the Phase 1/2 analysis before asking the assistant to write code.
- **IDE & CLI Coding Agents**: Add [`security-master-rules.md`](prompts/03-security/security-master-rules.md) or [`master-senior-engineer.md`](prompts/01-software-engineering/master-senior-engineer.md) to your project's agent rules / custom instructions, and invoke targeted prompts (such as [`code-review.md`](prompts/01-software-engineering/code-review.md) or [`query-optimization.md`](prompts/04-database/query-optimization.md)) per task.
- **Team Workflows**: Pair [`templates/`](templates/bug-report.md) with [`prompts/`](prompts/01-software-engineering/problem-solving.md) so every developer supplies consistent context and acceptance criteria.

---

## Supported AI Assistants

All prompts in IronByte Prompts are written in vendor-neutral Markdown and work with:

- ChatGPT / OpenAI models
- Claude (Anthropic)
- Gemini (Google)
- GitHub Copilot
- Cursor
- Windsurf
- Any general-purpose or local LLM coding assistant

---

## Quality & Security Principles

Every prompt and documentation guide in this repository enforces strict defensive standards (detailed in [Prompt & Security Standards](docs/prompt-standards.md) and [SECURITY.md](SECURITY.md)):

- **Zero hardcoded secrets**: Never embed passwords, API keys, tokens, private keys, or production credentials. Use environment variables for configuration and an appropriate secrets manager for production secrets when available.
- **Constants vs. secrets distinction**: Legitimate mathematical, protocol, or application limit constants are not treated as security vulnerabilities.
- **OWASP & Injection Defense**: Parameterized queries, strict allowlists for dynamic identifiers, server-side input validation, XSS encoding, CSRF protection, and backend authorization/ownership checks.
- **Clean Error Handling & Logging**: Never expose stack traces to clients or log credentials, tokens, or sensitive personal data.
- **Verification Integrity**: Never claim code is secure or tests pass without executing actual checks; never disable security checks or weaken tests to force a green build.
- **Authorized Testing Only**: All security auditing and testing prompts are strictly for defensive engineering and authorized systems.

---

## Contributing

Contributions are welcome! Whether you want to submit a new prompt, refine an existing checklist, add a real-world example, or fix a broken link:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [Prompt & Security Standards](docs/prompt-standards.md).
2. Check existing prompts so you do not duplicate coverage.
3. Ensure every new prompt under `prompts/` includes all required sections and metadata fields.
4. Submit a pull request using the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).

All pull requests to `main` are automatically checked by [`.github/workflows/markdown-validation.yml`](.github/workflows/markdown-validation.yml) for broken relative links, empty prompts, and missing required prompt sections.

---

## Project Roadmap

Planned additions and improvements (tracked cleanly here rather than as empty placeholder files):

- [ ] **08 — Frontend & Accessibility (`08-frontend-ui/`)**: Component architecture, state management, web accessibility (WCAG), and frontend bundle/rendering optimization prompts.
- [ ] **09 — Cloud & Kubernetes (`09-cloud-infrastructure/`)**: Terraform/IaC review, Kubernetes manifest hardening, and cloud IAM least-privilege prompts.
- [ ] **10 — AI & RAG Engineering (`10-ai-rag-engineering/`)**: Prompt injection defense for RAG pipelines, retrieval evaluation, and structured-output validation prompts.
- [ ] **Local CLI Validator**: Lightweight cross-platform script for contributors to run Markdown and prompt-schema checks locally before pushing.
- [ ] **Multilingual Guides**: Translated getting-started guides (French / Arabic / Spanish) while keeping core technical prompts consistent.

---

## Disclaimer

AI coding assistants can produce incorrect, incomplete, or insecure code even when guided by well-structured prompts. **Human engineers remain fully responsible** for reviewing, testing, scanning, and validating all code, configurations, and migrations before deploying to any environment. Security prompts in this repository are provided strictly for defensive development and authorized testing.

---

## License

This project is open source and licensed under the [MIT License](LICENSE).
