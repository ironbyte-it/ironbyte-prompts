# Unit Testing & Edge-Case Coverage

## Metadata
- ID: IB-QA-001
- Category: Testing & QA
- Difficulty: Beginner
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design and write deterministic, maintainable unit tests that cover normal paths, boundary values, invalid inputs, permission checks, and failure modes—without over-mocking real logic or weakening assertions.

## When to use
- Writing unit tests for new business logic, validators, domain services, or utility functions.
- Adding a regression test before or after fixing a bug.
- Auditing an existing unit test suite for brittle mocks or missing failure-path coverage.

## Required context
- **Target module**: Source code of the function, class, or service under test.
- **Test framework**: e.g., `pytest`, `Jest`, `Vitest`, `JUnit 5`, `Go testing`, `xUnit`.
- **Existing test conventions**: Setup patterns, factories/fixtures, and mocking style used in the repo.

## Instructions

````text
ROLE: SENIOR QA & TEST ENGINEER

Write a thorough, deterministic unit test suite for the provided module using the repository's existing test framework and conventions.

TARGET CONTEXT:
- Language & Test Framework: [e.g., Python 3.12 + pytest / TypeScript + Vitest]
- Source Code Under Test:
[Paste target file(s) and dependencies/types]
- Existing Test Example (if available):
[Paste one existing test file to match style]

UNIT TESTING STANDARDS:
1. Cover All Meaningful Behaviors:
   - Happy path(s) with representative inputs.
   - Boundary and edge cases (empty inputs, zero, negative numbers, max lengths, timezone/UTF-8 edge cases, null/undefined).
   - Invalid inputs and validation failures.
   - Authorization / permission guard logic if handled in the unit.
   - External dependency failures (timeouts, exceptions, unexpected return values).
2. Keep Tests Honest & Independent:
   - Mock only true I/O boundaries (network, clock, filesystem, external APIs)—never mock the business logic under test just to force a pass.
   - Each test must be isolated, deterministic (no reliance on wall-clock time, random seeds, or test execution order), and self-cleaning.
   - Assert exact behavior and error types/messages, not trivial "not null" checks.
3. Never Delete or Relax Existing Assertions:
   - If a test reveals a real bug in the implementation, report the bug clearly instead of altering the test to make it pass.

OUTPUT:
1. Test Case Matrix (grouping Normal, Boundary, Error, and Security/Permission cases)
2. Complete Test File Code (following repo conventions)
3. Exact Command to Run Tests & Expected Coverage Notes (never claim tests passed unless actually executed)
````

## Expected output
A structured test case matrix covering normal, boundary, error, and permission paths, followed by runnable unit test code matching repo conventions and exact test execution commands.

## Validation checklist
- [ ] Tests actually execute and pass after your final edit.
- [ ] Tests fail when the core behavior or validation check is intentionally broken (sanity check against vacuous assertions).
- [ ] No real network calls, database writes, or unseeded randomness make tests flaky.
- [ ] Existing tests were neither removed nor weakened.

## Limitations
- Unit tests validate isolated logic and mocked boundaries; they cannot prove database queries, serialization, middleware, or real integrations work end to end. Pair with [integration-testing.md](integration-testing.md).

## How to use
1. Paste the module under test plus one existing test file from your repo for style consistency.
2. Run the generated tests locally and inspect any failures—they may expose real edge-case bugs in your implementation.
