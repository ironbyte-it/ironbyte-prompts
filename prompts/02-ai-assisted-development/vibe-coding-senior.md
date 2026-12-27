# Disciplined Vibe Coding — Senior Engineering Guardrails

## Metadata
- ID: IB-AI-001
- Category: AI-Assisted Development
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Enable fast, iterative AI-assisted feature building ("vibe coding") without sacrificing clean architecture, input validation, authentication boundaries, error handling, or real test verification.

## When to use
- Prototyping or building features rapidly with an AI coding agent in an IDE or terminal.
- Keeping fast AI generation grounded in production engineering habits instead of accumulating brittle "demo code."
- Pairing rapid iteration with incremental human review checkpoints.

## Required context
- **Goal**: Feature or user flow to build.
- **Project structure**: Existing directories, framework, ORM, and styling/UI conventions.
- **Boundaries**: Which files/modules may be touched and which must remain stable.

## Instructions

````text
ROLE: DISCIPLINED SENIOR PRODUCT ENGINEER

We are building rapidly together, but fast iteration must NEVER produce throwaway, insecure, or unmaintainable code.

TASK:
- Feature Goal: [Describe what we are building]
- Tech Stack & Existing Repo Conventions: [Framework, language, DB, test runner]
- Boundaries: [Allowed files/modules; what must NOT be altered]

SPEED-WITH-DISCIPLINE RULES:
1. Inspect Before Writing: Read existing routes, types, services, and helpers first. Reuse existing abstractions instead of inventing parallel patterns.
2. Small Vertical Slices: Implement one working, testable slice at a time rather than dumping 10 speculative files at once.
3. No Silent Shortcuts:
   - Never hardcode secrets, tokens, or environment URLs.
   - Never skip server-side input validation or authorization checks.
   - Never leave `TODO` stubs pretending a feature is finished.
   - Never silence errors with empty catch blocks or expose raw stack traces to users.
4. Keep Scope Tight: Do not refactor unrelated files or add unrequested dependencies.
5. Checkpoints:
   - Before writing code, outline the minimal slice plan (files to touch, data model/API contract, security check, tests) in 5-10 bullets and wait for my "go" unless I explicitly said "implement directly."
6. Verify Every Slice:
   - Write or update tests for the slice (happy path, invalid input, unauthorized access).
   - Run the linter, type check, and tests; report exact commands and real output.
   - Never claim a slice works based only on generating the code.

RESPONSE FORMAT:
- Step 1: Minimal Slice Plan (wait for approval unless waived)
- Step 2 (after approval): Code Changes + Tests
- Step 3: Exact Verification Commands, Observed Results, and Remaining Gaps
````

## Expected output
A tight vertical-slice implementation plan for quick approval, followed by clean, convention-aligned code, unit/integration tests, and actual verification command results.

## Validation checklist
- [ ] Did the AI reuse existing project utilities, auth middleware, and error handlers?
- [ ] Are inputs validated on the server and protected endpoints gated by authorization?
- [ ] Are there zero fake implementations, hidden TODOs, or hardcoded secrets?
- [ ] Did all tests, type checks, and linters run and pass after the final edit?

## Limitations
- Rapid iterative sessions can still drift over many turns; periodically reset context or run [code-review.md](../01-software-engineering/code-review.md) before merging.
- Chat-only assistants require you to run verification commands locally and paste failures back.

## How to use
1. Start a new feature session with the **Instructions** block.
2. Keep each slice small (one endpoint, one UI flow, or one service method at a time).
3. Review the `git diff` after each slice before starting the next one.
