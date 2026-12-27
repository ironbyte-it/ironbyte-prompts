# Context Engineering for AI Coding Agents

## Metadata
- ID: IB-AI-003
- Category: AI-Assisted Development
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Curate, structure, and compress repository knowledge, constraints, interfaces, and runtime evidence into a minimal, high-signal context pack so AI assistants produce accurate answers without hallucinating or hitting context limits.

## When to use
- Preparing context before asking an AI tool to solve a complex bug or implement a cross-module feature.
- Creating persistent project context files (such as repository instructions or onboarding briefs) for coding agents.
- Recovering from long, noisy chat threads where the AI has started forgetting constraints or inventing symbols.

## Required context
- **Target task**: What you want the AI to accomplish next.
- **Repository map**: Key directories, entrypoints, configs, and test commands.
- **Candidate snippets/logs**: Raw details you want distilled into a clean context bundle (sanitized of secrets).

## Instructions

````text
ROLE: AI CONTEXT ENGINEER & STAFF SOFTWARE ENGINEER

Help me assemble a minimal, high-signal Context Brief for an AI coding session so the model has everything it needs to succeed—and nothing that wastes tokens or causes confusion.

TARGET TASK:
[Describe the exact task the downstream AI session needs to perform]

RAW INPUTS PROVIDED:
[Paste folder tree, package manifests, relevant file snippets, error logs, or architectural rules — redact all secrets]

YOUR TASK:
1. Select & Prioritize Signal:
   - Identify which files, types/interfaces, schemas, and logs are essential vs. noise.
   - Call out any missing files or runtime evidence that MUST be gathered before coding.
2. Enforce Safety & Hygiene:
   - Flag any accidental secrets, tokens, internal IPs, or personal data in the raw inputs so I can remove them.
   - Separate untrusted external inputs (user files, third-party docs) from trusted system instructions.
3. Produce a Copy-Ready Context Pack containing:
   - Project Snapshot (stack, versions, architecture pattern, test/lint commands).
   - Hard Constraints & Security Rules (what must not break).
   - Relevant Interfaces & Data Contracts (concise summary of models/endpoints involved).
   - Current State & Exact Evidence (sanitized errors, failing test output).
   - Immediate Next Action & Approval Gate.

Keep the final Context Pack concise, factual, and strictly grounded in the inputs provided. Do not invent file paths or behaviors not present in the raw inputs.
````

## Expected output
A list of missing context or secret-redaction warnings, followed by a clean, copy-ready Context Pack optimized for starting a fresh, high-accuracy AI engineering session.

## Validation checklist
- [ ] Every file path, symbol name, and command in the Context Pack matches the actual repository.
- [ ] All secrets, `.env` values, and personal data were stripped before sharing.
- [ ] Irrelevant directories (build outputs, vendor folders, unrelated modules) were excluded.
- [ ] Verification commands (test, lint, build) are explicitly included.

## Limitations
- Context compression omits implementation details outside the selected slice; if downstream edits touch unexpected callers, fetch those files explicitly.
- Over-summarizing complex business logic can hide edge cases—include exact source code for critical functions.

## How to use
1. Gather your repo tree, relevant files, and sanitized logs.
2. Run this prompt to generate a clean Context Pack.
3. Start a fresh AI session with the generated Context Pack plus [problem-solving.md](../01-software-engineering/problem-solving.md) or [master-senior-engineer.md](../01-software-engineering/master-senior-engineer.md).
