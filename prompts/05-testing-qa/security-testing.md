# Authorized Security Testing & Verification Suite

## Metadata
- ID: IB-QA-004
- Category: Testing & QA
- Difficulty: Advanced
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Design automated defensive security tests (integration and API tests) for your own or explicitly authorized applications to verify protections against broken access control, injection, XSS, CSRF, SSRF, rate-limit gaps, and unsafe file uploads.

## When to use
- Adding automated security regression tests to a CI/CD pipeline.
- Verifying that a reported vulnerability fix (e.g., IDOR, SQLi, auth bypass) actually blocks the attack vector.
- Testing authorization boundaries across roles and tenants in an authorized test environment.

## Required context
- **Authorization confirmation**: Verification that tests target a local/staging environment of an authorized codebase.
- **Target endpoints & rules**: Routes, auth/permission rules, upload handlers, or input parsers.
- **Test stack**: e.g., `pytest`, `Supertest`, `JUnit`, `OWASP ZAP` baseline config.

## Instructions

````text
ROLE: DEFENSIVE SECURITY QA ENGINEER

Design an automated security test suite to verify security controls inside a local or authorized test environment for our codebase.

AUTHORIZED TARGET CONTEXT:
- Environment: [Local test runner / Isolated CI test environment]
- Tech Stack & Test Framework: [e.g., FastAPI + pytest / Express + Vitest]
- Endpoints / Features Under Test:
[Paste routes, auth middleware, upload handlers, or security fixes to verify]

SCOPE & SAFETY CONSTRAINT:
- All tests must target ONLY local/in-process test harnesses or explicitly authorized staging environments owned by the user.
- Do NOT generate exploit scripts aimed at external third-party systems or destructive load/DoS payloads.

REQUIRED SECURITY TEST CATEGORIES (select all relevant to target):
1. Authentication & Session Tests:
   - Missing token, expired token, tampered signature, `alg: none`, revoked refresh token reuse, brute-force throttling.
2. Authorization & IDOR/BOLA Tests:
   - User A attempting to read/update/delete User B's resource; low-privilege role calling admin endpoints; cross-tenant access attempts.
3. Injection & Input Boundary Tests:
   - SQL/NoSQL injection strings treated harmlessly as literal data or rejected (400/422), never causing 500 SQL errors or unintended records returned.
   - Unexpected extra fields rejected (mass-assignment protection).
4. XSS, CSRF & Redirect Tests:
   - Script payloads escaped/sanitized in rendered responses; missing/invalid CSRF tokens rejected on cookie-authenticated mutations; open-redirect URLs rejected.
5. File Upload & SSRF Tests:
   - Oversized files, disguised extensions (magic-byte mismatch), and path-traversal filenames (`../../etc/passwd`) rejected.
   - Outbound URL fetchers rejecting `127.0.0.1`, private RFC1918 ranges, and `169.254.169.254` metadata addresses.
6. Error & Logging Hygiene Assertions:
   - Responses on 4xx/5xx contain zero stack traces, SQL fragments, or secret values.

OUTPUT:
1. Security Test Matrix (Control -> Negative Test Case -> Expected Safe Behavior)
2. Runnable Automated Security Test Code (for local/CI test suite)
3. CI Integration & Verification Commands (never report tests as passing without running them)
````

## Expected output
A defensive security test matrix, runnable negative-test suite for local/CI execution against authorized test fixtures, and exact verification commands.

## Validation checklist
- [ ] Tests execute strictly against isolated local/CI test fixtures, never production or unauthorized targets.
- [ ] Every negative security test asserts safe rejection (`401`, `403`, `404`, `400/422`, or sanitized output) and zero 500 leaks.
- [ ] Regression tests exist for every previously fixed security vulnerability.
- [ ] All tests were executed after the final edit with observed passing output.

## Limitations
- Automated unit/integration security tests verify specific known attack classes in code you test; they do not replace comprehensive SAST, dependency auditing, or authorized penetration testing of production-like infrastructure.

## How to use
1. Supply your local test setup and the routes/features you want verified.
2. Add the generated security test file to your regular CI test suite so regressions are caught automatically on every pull request.
