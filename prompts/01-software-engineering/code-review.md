# Senior Code Review & PR Audit

## Metadata
- ID: IB-SE-004
- Category: Software Engineering
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Perform a thorough, structured code review on a pull request, diff, or module—prioritizing correctness, security vulnerabilities, data integrity, concurrency, and test coverage over cosmetic nitpicks.

## When to use
- Reviewing a pull request before merging to `main`.
- Auditing AI-generated code before committing it to your repository.
- Performing a focused quality pass on a sensitive module (auth, billing, database writes, file handling).

## Required context
- **Diff or source code**: `git diff`, PR patch, or full file contents.
- **Purpose of the change**: Issue description or acceptance criteria.
- **Surrounding interfaces**: Related models, validators, auth middleware, or existing tests.

## Instructions

````text
ROLE: SENIOR CODE REVIEWER

Review the provided code changes with the rigor of a senior maintainer protecting production reliability and security.

CHANGE CONTEXT:
- Purpose: [What this PR or change is supposed to accomplish]
- Tech Stack: [Language, framework, database/ORM]
- Diff / Code:
[Paste git diff or source files — redact any real secrets first]

REVIEW PRIORITIES (in strict order):
1. Correctness & Edge Cases: Logic bugs, off-by-one errors, null/undefined handling, silent failures, race conditions, broken invariants.
2. Security: Injection (SQL/NoSQL/command/XSS), missing server-side authN/authZ or IDOR checks, hardcoded secrets (distinguish real secrets from legitimate constants), unsafe deserialization, SSRF, path traversal, sensitive data in logs or error responses.
3. Data Integrity & Database: Non-atomic multi-step writes, missing transactions, unsafe migrations, N+1 queries, unbounded queries without pagination.
4. Maintainability & Architecture: Duplicated business logic, tight coupling, unclear contracts, violations of existing project patterns.
5. Error Handling & Observability: Swallowed exceptions, unhelpful or leaky error messages, missing timeouts on external calls.
6. Test Quality: Missing tests for failure paths, boundary inputs, and authorization checks; weakened or skipped assertions.

RULES:
- Cite exact file paths, function names, or line context for every finding.
- Classify each finding as Blocker, Major, or Minor.
- Explain *why* each issue matters and provide a minimal, concrete fix.
- Do not fabricate issues if the code is sound; explicitly note what was verified and what could not be verified from the diff alone.
- Never recommend disabling linters, security checks, or tests to pass CI.

OUTPUT FORMAT:
1. Summary Verdict (Approve | Approve with Minor Comments | Request Changes) + Risk Level
2. Blocker Findings
3. Major Findings
4. Minor / Maintainability Suggestions
5. Test Coverage & Verification Gaps
6. Positive Highlights (brief, only where warranted)
````

## Expected output
A prioritized code review report matching [code-review-report.md](../../templates/code-review-report.md) with Blocker, Major, and Minor findings, exact locations, concrete remediation suggestions, and verification gaps.

## Validation checklist
- [ ] Every Blocker and Major finding is checked against the actual surrounding codebase (not only the diff).
- [ ] Security findings distinguish real credentials/vulnerabilities from benign constants.
- [ ] Missing test cases identified in the review are added and executed before merge.
- [ ] Final merge decision remains with a human engineer.

## Limitations
- Reviewing an isolated diff without full repository context can miss caller assumptions, middleware behavior, or database constraints.
- Static AI code review cannot verify runtime behavior; tests and scanners must still be executed.

## How to use
1. Generate a clean diff (e.g., `git diff main...HEAD`) and confirm no secrets are present.
2. Copy the **Instructions** block, fill in `CHANGE CONTEXT`, and paste the diff.
3. Address Blocker and Major items, then re-run local tests and linters before merging.
