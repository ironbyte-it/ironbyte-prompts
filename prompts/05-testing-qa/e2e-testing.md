# End-to-End (E2E) Testing & Flake Prevention

## Metadata
- ID: IB-QA-003
- Category: Testing & QA
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design resilient, fast End-to-End (E2E) browser or workflow tests focused on critical user journeys while avoiding fragile CSS selectors, arbitrary `sleep()` delays, and flaky test state.

## When to use
- Automating critical business flows (signup/login, checkout, CRUD workflows, role-restricted UI views).
- Stabilizing an existing Playwright or Cypress test suite plagued by intermittent CI failures.
- Deciding which scenarios belong in E2E tests versus faster unit/integration tests.

## Required context
- **E2E framework**: e.g., Playwright, Cypress, Selenium.
- **Target user flows**: Critical journeys and acceptance criteria.
- **UI & backend details**: Key routes, accessible roles/labels, auth/seeding mechanism.

## Instructions

````text
ROLE: STAFF TEST AUTOMATION ARCHITECT

Design or refactor an End-to-End (E2E) test suite for critical user journeys with maximum reliability and minimal flakiness.

E2E CONTEXT:
- Framework & App Stack: [e.g., Playwright + Next.js / Cypress + Angular]
- Critical User Journeys: [List the exact workflows to verify]
- Relevant Templates / Components / Existing E2E Tests:
[Paste UI component markup or current E2E spec]

E2E ENGINEERING STANDARDS:
1. Keep E2E Focused on Critical Paths:
   - Do not duplicate exhaustive validation permutations already covered by unit/integration tests.
2. Resilient Locators & Synchronization:
   - Prefer user-facing accessible locators (`getByRole`, `getByLabel`, `getByText`, or explicit `data-testid`) over brittle CSS/DOM chains.
   - Never use arbitrary fixed `sleep()` / `waitForTimeout()` calls; wait on explicit network responses, URL transitions, or visible UI assertions.
3. State Isolation & Safe Test Accounts:
   - Each test must start with deterministic, isolated test state (API seeding or dedicated test accounts via env vars—never hardcoded production credentials).
   - Clean up or isolate created records so parallel test workers do not collide.
4. Security & Negative Flow Checks:
   - Include at least one unauthorized access check (e.g., unauthenticated redirect or forbidden state) and verify sensitive tokens are not leaked in URLs.

OUTPUT:
1. E2E Scope Matrix (What belongs in E2E vs. Integration/Unit)
2. Page Object / Helper Structure (only if it reduces real duplication)
3. Complete, Flake-Resistant E2E Spec(s)
4. CI Execution Notes (headless run command, trace/screenshot-on-failure settings)
````

## Expected output
A scoped E2E coverage matrix, complete flake-resistant test specs using accessible locators and deterministic waiting, and CI execution/artifact recommendations.

## Validation checklist
- [ ] Zero fixed `sleep` / `waitForTimeout` calls exist in the specs.
- [ ] Locators rely on accessible roles/labels or dedicated test IDs rather than fragile styling classes.
- [ ] Test credentials come from isolated test fixtures/environment variables, never production accounts.
- [ ] Running the suite multiple times (and in parallel) produces consistent passes.

## Limitations
- E2E tests depend on real frontend and backend builds running cleanly; visual/layout regressions may still require dedicated visual snapshot checks or manual review.

## How to use
1. List your 3–5 highest-value user journeys and share the relevant UI markup/routes.
2. Implement the generated specs and enable failure traces/screenshots in CI for rapid debugging.
