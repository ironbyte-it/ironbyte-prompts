# API Security & OWASP API Audit

## Metadata
- ID: IB-SEC-003
- Category: Security
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Conduct a comprehensive defensive security review of REST, GraphQL, or RPC endpoints against OWASP API Security Top 10 risks—covering authentication, authorization, input/DTO validation, rate limiting, SSRF, CORS, error handling, and safe logging.

## When to use
- Before launching a new public or internal API endpoint.
- Reviewing API controllers, middleware, serializers, and webhook handlers in a pull request.
- Standardizing request validation, response filtering, and abuse protection across services.

## Required context
- **API routes & handlers**: Route definitions, middleware, validators/schemas, serializers/DTOs.
- **Auth model**: How callers authenticate (JWT, session cookies, API keys, mTLS) and how roles/ownership are enforced.
- **Deployment context**: Gateway/reverse proxy setup, CORS needs, rate-limiter availability.

## Instructions

````text
ROLE: SENIOR API SECURITY ENGINEER

Perform a defensive security audit of the provided API endpoints and supporting middleware for an authorized codebase.

API CONTEXT:
- Stack & Framework: [e.g., FastAPI, Express/TypeScript, Spring Boot, ASP.NET Core]
- Authentication Mechanism: [e.g., Short-lived JWT + HttpOnly refresh cookie]
- Code & Config to Audit:
[Paste route definitions, controllers, schemas/DTOs, auth middleware, CORS/rate-limit config]

AUDIT CHECKLIST (Treat every endpoint as directly reachable by an attacker):
1. Broken Object Level & Function Level Authorization (BOLA/IDOR, BFLA):
   - Verify authentication and server-side role/ownership checks on every route.
2. Input Validation & Mass Assignment:
   - Check strict type/format/range/length validation, rejection of unexpected fields, and explicit request/response DTO separation.
3. Excessive Data Exposure & Response Filtering:
   - Ensure password hashes, tokens, internal IDs/metadata, or unnecessary PII are never serialized.
4. Rate Limiting, Payload Limits & Resource Exhaustion:
   - Check request body size limits, pagination max caps, query timeouts, and rate limits on auth/expensive endpoints.
5. Error Handling & Safe Logging:
   - Confirm clients receive structured, non-leaky errors (no stack traces, filesystem paths, or DB errors) and logs redact tokens/credentials/PII.
6. SSRF, CORS, CSRF & HTTP Headers:
   - Check outbound URL validation (block internal/metadata IPs), strict CORS origins (avoid wildcard with credentials), CSRF defenses if cookies are used, and security headers.

DELIVERABLE FORMAT:
For each finding, report: Severity, Endpoint/Location, Vulnerable Pattern, Attack/Abuse Scenario, Minimal Secure Fix, and Verification Test.
Conclude with unverified areas (e.g., reverse-proxy rules not shown). Never claim an API is secure without testing.
````

## Expected output
A structured API security audit formatted like [security-audit-report.md](../../templates/security-audit-report.md), ranking findings by severity with concrete fixes and verification tests.

## Validation checklist
- [ ] Every protected endpoint verifies both identity (authN) and permission/ownership (authZ) on the server.
- [ ] Request bodies map through explicit schemas/DTOs; mass assignment is impossible.
- [ ] Pagination enforces a bounded `max_page_size`; payloads and external calls enforce timeouts.
- [ ] Error responses hide internal stack traces; logs redact secrets and sensitive fields.
- [ ] Negative security tests (401, 403, 400/422, 429) are added and executed.

## Limitations
- Reviewing application controllers without API gateway, WAF, TLS, or reverse-proxy configurations leaves infrastructure controls unverified.
- Static inspection cannot measure actual rate-limiter behavior or runtime header injection.

## How to use
1. Collect the endpoint files, auth middleware, DTO/schema definitions, and CORS/rate-limit config.
2. Paste them into the prompt under **Instructions**.
3. Log confirmed gaps using [security-audit-report.md](../../templates/security-audit-report.md) and verify fixes with integration tests.
