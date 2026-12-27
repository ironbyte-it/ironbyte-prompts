# Getting Started with IronByte Prompts

Welcome to **IronByte Prompts** — an open-source prompt engineering library built for developers, software engineers, students, and security-conscious builders.

> "Don't let AI replace your engineering skills. Use AI to strengthen them."

## 1. Choose the Right Prompt

Browse the library by engineering task:

| Goal | Category | Starting Point |
| :--- | :--- | :--- |
| Full-project engineering partner with approval gates | [01-software-engineering](../prompts/01-software-engineering/master-senior-engineer.md) | `master-senior-engineer.md` |
| Targeted bug investigation or feature fix | [01-software-engineering](../prompts/01-software-engineering/problem-solving.md) | `problem-solving.md` |
| Disciplined AI-assisted feature building | [02-ai-assisted-development](../prompts/02-ai-assisted-development/vibe-coding-senior.md) | `vibe-coding-senior.md` |
| Comprehensive security & anti-hardcoding policy | [03-security](../prompts/03-security/security-master-rules.md) | `security-master-rules.md` |
| Schema design, indexing, or slow query tuning | [04-database](../prompts/04-database/query-optimization.md) | `database-design.md` / `query-optimization.md` |
| Unit, integration, E2E, or authorized security tests | [05-testing-qa](../prompts/05-testing-qa/unit-testing.md) | `unit-testing.md` |
| Dockerfile, CI/CD, or deployment readiness review | [06-devops](../prompts/06-devops/docker-review.md) | `docker-review.md` |
| Profiling-guided CPU, memory, or scalability review | [07-performance](../prompts/07-performance/performance-audit.md) | `performance-audit.md` |

## 2. Gather Your Context First

AI outputs are only as accurate as the context you provide. Before running a prompt, prepare:

- **Relevant code or file paths** (only the modules involved, not your entire repository).
- **Exact error messages, stack traces, or query plans** (`EXPLAIN ANALYZE`, test output, profiler snapshots).
- **Tech stack and versions** (language, framework, database engine, runtime).
- **Constraints and acceptance criteria** (backwards compatibility, performance targets, security boundaries).

Never paste real passwords, API keys, tokens, or private customer data into any prompt. Redact or replace secrets with synthetic placeholders first.

## 3. Run the Prompt Safely

1. Open the prompt file and read **When to use**, **Required context**, and **Limitations**.
2. Copy the content inside the **Instructions** section.
3. Replace any `[PLACEHOLDER]` fields with your real technical context (with secrets redacted).
4. Paste the prompt into your AI assistant (ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, etc.), or save high-frequency rule sets like [security-master-rules.md](../prompts/03-security/security-master-rules.md) as project rules / system instructions.
5. **Review the AI's analysis before letting it edit code.** Most IronByte prompts include an explicit approval gate so you stay in control of architectural and security decisions.

## 4. Verify Before Merging

Use the **Validation checklist** at the end of every prompt to verify the result:

- Run unit, integration, and regression tests locally.
- Run linters, type checks, and security/dependency scanners.
- Inspect the `git diff` line by line for unintended edits, missing authorization checks, or exposed secrets.

See [prompt-execution-examples.md](../examples/prompt-execution-examples.md) and [real-world-use-cases.md](../examples/real-world-use-cases.md) for complete walkthroughs.
