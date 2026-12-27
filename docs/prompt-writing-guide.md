# Prompt Writing Guide

Great engineering prompts read like crisp technical specifications, not vague wishes. Use this guide when creating new prompts or tailoring existing ones for your team.

## Core Principles

1. **Assign a concrete engineering mandate, not a generic persona.**
   Define responsibilities, constraints, and decision priorities (e.g., `Security > Correctness > Maintainability > Performance`).
2. **Require investigation before implementation.**
   Force the AI to inspect existing code, trace root causes, and list missing context instead of guessing.
3. **Include explicit approval gates for code changes.**
   Require a problem analysis, proposed plan, risk assessment, and test strategy before edits are applied.
4. **Prevent fabricated claims.**
   Instruct the AI never to invent file paths, APIs, benchmark numbers, or test passes it did not observe.
5. **Demand a structured output.**
   Specify exact headings (root cause, modified files, security impact, verification commands) so outputs are easy to review and audit.

## Anatomy of an IronByte Prompt

Every prompt in `prompts/` follows the schema defined in [Prompt Standards](prompt-standards.md):

- **Metadata**: Enables filtering by category, difficulty, version, and tool compatibility.
- **Objective & When to use**: Prevents applying the wrong tool (e.g., using a performance audit prompt when the real problem is a broken database constraint).
- **Required context**: Tells the user exactly what inputs to prepare before running the prompt.
- **Instructions**: The self-contained, copy-ready prompt text.
- **Expected output**: Defines the exact deliverables the AI must return.
- **Validation checklist**: Gives the human engineer concrete steps to verify the AI's work.
- **Limitations**: States assumptions and blind spots honestly.
- **How to use**: Explains how to adapt placeholders or attach the prompt to an AI workflow.

## Practical Techniques

### Use Bracketed Placeholders for Variable Inputs

```text
TECH_STACK: [e.g., Python 3.12, FastAPI, PostgreSQL 16]
AFFECTED_FILES: [List file paths or paste relevant snippets]
CONSTRAINTS: [e.g., Must keep public API v1 backwards compatible]
```

### Separate Policy from Task

- **Policy prompts** (like [security-master-rules.md](../prompts/03-security/security-master-rules.md)) establish non-negotiable guardrails for an entire repository or session.
- **Task prompts** (like [problem-solving.md](../prompts/01-software-engineering/problem-solving.md)) focus on solving one concrete engineering problem cleanly.

### Keep Instructions Tool-Agnostic

Write prompts so they work in chat interfaces, IDE copilots, and CLI coding agents alike. Avoid relying on proprietary UI commands unless the prompt is explicitly dedicated to a specific tool.

## Anti-Patterns to Avoid

- **"Fix everything and make it production-ready"**: Too broad; produces sweeping, risky rewrites.
- **Implicit assumptions**: Failing to specify whether breaking API or schema changes are permitted.
- **Security theater**: Asking the AI to "make sure it is 100% secure" instead of asking for concrete checks (parameterized queries, server-side authorization, input validation, test cases).
- **Skipping verification**: Accepting code without asking for exact test and verification commands.
