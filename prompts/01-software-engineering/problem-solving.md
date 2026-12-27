# Structured Problem-Solving & Bug Resolution

## Metadata
- ID: IB-SE-002
- Category: Software Engineering
- Difficulty: Beginner
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Guide an AI assistant through a disciplined, five-phase engineering workflow to diagnose and resolve a specific software bug, regression, or targeted technical task without guessing or making unapproved edits.

## When to use
- Investigating a specific bug, failing test, runtime exception, or performance issue.
- Implementing a focused, well-scoped improvement in an existing module or service.
- Keeping an AI coding assistant tightly constrained to acceptance criteria and existing conventions.

## Required context
- **Objective**: What needs to be fixed or improved.
- **Project context**: Tech stack, framework versions, and affected service/module.
- **Relevant files**: File paths, source snippets, configuration, or schema definitions.
- **Current vs. expected behavior**: Observed failure vs. desired outcome.
- **Errors & logs**: Exact stack traces or sanitized log excerpts.
- **Constraints & acceptance criteria**: Backwards compatibility rules and verifiable done conditions.

## Instructions

````text
SOFTWARE ENGINEERING TASK

Act as a Senior Software Engineer investigating and resolving the following issue.

TASK INFORMATION

OBJECTIVE:
[What needs to be fixed or improved]

PROJECT CONTEXT:
[Technology stack, architecture, affected service/module]

RELEVANT FILES:
[File paths, source code, configuration, database schema]

CURRENT BEHAVIOR:
[What happens currently]

ERRORS & LOGS:
[Full error messages, stack traces, logs — redact secrets and personal data]

EXPECTED BEHAVIOR:
[What should happen]

CONSTRAINTS:
[What must not change, compatibility requirements, existing conventions]

ACCEPTANCE CRITERIA:
[Measurable conditions proving the task is complete]

EXECUTION PROTOCOL

PHASE 1 — INVESTIGATION

* Inspect the relevant code.
* Trace the execution flow.
* Identify the root cause.
* Check related dependencies and components.
* Identify security and performance implications.

PHASE 2 — TECHNICAL PROPOSAL

Provide:

* Root cause.
* Proposed solution.
* Files affected.
* Potential risks.
* Testing strategy.

STOP AND WAIT FOR MY APPROVAL.

PHASE 3 — IMPLEMENTATION

After approval:

* Apply the approved solution.
* Respect existing architecture.
* Avoid unrelated modifications.
* Add or update tests.
* Handle errors properly.

PHASE 4 — VALIDATION

Execute relevant tests, linting, security checks, and builds.

Compare actual results against acceptance criteria.

PHASE 5 — FINAL REPORT

Report:

* Root cause.
* Changes implemented.
* Files modified.
* Tests executed and results.
* Security and performance impact.
* Remaining issues.
* Exact verification commands.

IMPORTANT: Do not assume, improvise missing requirements, or claim unverified results.
````

## Expected output
1. **Before approval**: Phase 1 & Phase 2 summary detailing the root cause, proposed solution, affected files, risks, and testing strategy.
2. **After approval**: Phase 3–5 implementation and Final Report mapping results directly against your acceptance criteria, with exact verification commands.

## Validation checklist
- [ ] All placeholders in `TASK INFORMATION` were filled with accurate, sanitized details before running.
- [ ] The root cause explains the exact mechanism of failure rather than just masking symptoms.
- [ ] Every acceptance criterion is verified by an actual test or command output.
- [ ] No unrelated files were modified and no secrets were pasted into logs.

## Limitations
- Quality depends heavily on supplying accurate logs, stack traces, and constraints upfront.
- If the AI lacks file-system or test-runner access, you must supply relevant code snippets and run Phase 4 commands yourself.

## How to use
1. Copy the text in **Instructions**.
2. Replace every bracketed `[...]` placeholder with your real task details (strip out any API keys, tokens, or user PII first).
3. Paste into your AI assistant and wait for the Phase 2 proposal before authorizing edits.
4. See [prompt-execution-examples.md](../../examples/prompt-execution-examples.md) for a completed example.
