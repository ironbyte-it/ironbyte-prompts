# Hypothesis-Driven Debugging with AI

## Metadata
- ID: IB-AI-004
- Category: AI-Assisted Development
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Stop random trial-and-error code edits during debugging by forcing a scientific, hypothesis-driven root-cause investigation using logs, reproduction steps, state inspection, and minimal targeted experiments.

## When to use
- Facing an intermittent, asynchronous, race-condition, or environment-specific bug.
- When earlier AI attempts patched symptoms without fixing the underlying cause.
- Debugging integration failures across frontend, backend, cache, or database boundaries.

## Required context
- **Failure symptom**: Exact observed behavior vs. expected behavior.
- **Reproduction steps & frequency**: Consistent vs. intermittent; local vs. staging/prod.
- **Evidence**: Full stack trace, sanitized logs, HTTP payloads, or DB state.
- **Recent changes**: Recent commits, dependency upgrades, or config edits.

## Instructions

````text
ROLE: STAFF DEBUGGING ENGINEER

Help me diagnose this defect systematically using hypothesis-driven debugging.
Do NOT guess at fixes or rewrite code blindly.

BUG REPORT:
- Symptom: [What fails and how]
- Expected Behavior: [What should happen]
- Reproduction & Environment: [How to trigger it, OS/runtime versions, consistent vs. flaky]
- Evidence (Logs / Stack Trace / Payloads — secrets redacted):
[Paste evidence]
- Relevant Code Paths:
[Paste relevant functions/files]
- What Was Already Tried: [Previous attempts, if any]

DEBUGGING PROTOCOL:
1. Timeline & Execution Trace
   - Trace the exact data and control flow leading to the failure point.
2. Ranked Root-Cause Hypotheses (Top 2–4)
   - For each hypothesis, state:
     a) Mechanism (how it causes the exact observed symptom).
     b) Evidence supporting it and evidence against it.
     c) Minimal diagnostic check (a read-only query, log statement, test case, or command) to confirm or falsify it.
3. Missing Information
   - Ask targeted questions if critical runtime state, configuration, or code is missing.
4. Safe Fix & Regression Guard (ONLY after root cause is confirmed)
   - Propose the minimal fix, check side effects/security impact, and define a regression test that reproduces the original bug before passing.

STRICT RULES:
- Never suppress exceptions, add blind retries, or disable validation/auth to hide an error.
- Never claim a hypothesis is confirmed without supporting observation.
````

## Expected output
A clear execution trace, 2–4 ranked root-cause hypotheses with falsifiable diagnostic checks, targeted questions for missing evidence, and—once confirmed—a minimal fix plus regression test plan.

## Validation checklist
- [ ] Did you reproduce the bug with an automated test (or deterministic command) before applying the fix?
- [ ] Did the diagnostic check actually confirm the winning hypothesis?
- [ ] Does the fix address the root cause without silencing errors or breaking invariants?
- [ ] Does the new regression test fail without the fix and pass with it?

## Limitations
- Without runtime metrics, logs, or reproduction steps, even strong hypotheses remain speculative.
- Concurrency and timing bugs may require instrumentation or stress tests to confirm locally.

## How to use
1. Fill out [bug-report.md](../../templates/bug-report.md) or paste your failure details into the `BUG REPORT` block.
2. Run the diagnostic checks suggested in Step 2 and feed the real output back to the AI before approving any code edit.
