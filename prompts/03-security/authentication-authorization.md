# Authentication & Authorization Architecture Review

## Metadata
- ID: IB-SEC-004
- Category: Security
- Difficulty: Advanced
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Verify that authentication (identity verification) and authorization (access control) are cleanly separated, cryptographically sound, resistant to IDOR/BOLA and privilege escalation, and free from session, JWT, or OAuth2 implementation flaws.

## When to use
- Implementing or refactoring login, registration, password reset, MFA, JWT/session, or OAuth2/OIDC flows.
- Auditing RBAC, ABAC, or multi-tenant ownership checks across backend endpoints and frontend route guards.
- Reviewing account-recovery and token-revocation edge cases.

## Required context
- **Auth & permission code**: Login/logout/refresh handlers, password hashing, token issuance/verification, RBAC/ownership middleware.
- **Session/token architecture**: Cookies vs. bearer JWTs, refresh rotation, storage backend (DB/Redis).
- **Roles & tenant model**: Defined roles, permissions, and resource ownership rules.

## Instructions

````text
ROLE: IDENTITY & ACCESS SECURITY ARCHITECT

Review the following authentication and authorization implementation for defensive correctness in an authorized codebase.

SYSTEM CONTEXT:
- Stack & Auth Libraries: [e.g., Django / FastAPI / NestJS / Spring Security]
- Roles & Tenant Model: [Describe roles and who owns which resources]
- AuthN / AuthZ Code:
[Paste login, password reset, token/session, and authorization middleware/guards]

REVIEW CRITERIA:
1. Separation of Concerns:
   - Confirm authentication and authorization are distinct, explicit checks with deny-by-default behavior.
2. Password & Credential Lifecycle:
   - Verify Argon2id or properly tuned bcrypt (never custom crypto, plaintext, or weak hashes like MD5/SHA-256 without KDF).
   - Check brute-force throttling/lockout, timing-safe comparisons, and secure password reset tokens (single-use, short-lived, hashed at rest).
   - Confirm passwords and tokens are never logged or returned in responses.
3. Sessions, JWTs & Cookies:
   - For JWTs: verify strict validation of signature, allowed algorithms (reject `none`/unexpected `alg`), `exp`, `iss`, and `aud`; short access-token TTL; refresh-token rotation + reuse revocation.
   - For sessions/cookies: verify `HttpOnly`, `Secure`, `SameSite`, session regeneration on privilege change/login, and server-side revocation on logout.
   - Flag long-lived auth tokens stored in `localStorage`.
4. OAuth2 / OIDC (if used):
   - Verify exact redirect URI validation, `state`/`nonce` checks, PKCE for public clients, and server-side secret custody.
5. Backend Authorization & IDOR/BOLA:
   - Ensure frontend route guards/hidden UI buttons are NEVER treated as security boundaries.
   - Verify object ownership and tenant isolation on every read/write/delete endpoint.

OUTPUT:
- Critical & High Vulnerabilities (with exact attack path and minimal fix)
- Medium / Hardening Recommendations
- Missing Edge-Case & Privilege-Escalation Tests
- Unverified Dependencies or Config Assumptions
````

## Expected output
A severity-ranked identity and access audit detailing credential, token/session, OAuth2, and backend authorization gaps, paired with concrete fixes and privilege-escalation test cases.

## Validation checklist
- [ ] Passwords use Argon2id or bcrypt and are never logged or serialized.
- [ ] JWT verification pins permitted algorithms and validates `exp`, `iss`, and `aud`.
- [ ] Protected routes fail closed (401/403) when auth middleware is absent or token is invalid.
- [ ] Cross-user and cross-tenant IDOR/BOLA tests fail with 403/404 as designed.
- [ ] Password reset and refresh-token revocation work end to end.

## Limitations
- Cannot verify runtime secret strength, TLS termination, or identity-provider console settings (e.g., OAuth redirect allowlists in external dashboards) from source code alone.

## How to use
1. Gather all authentication handlers, token/session utilities, and authorization guards/policies.
2. Paste them into the **Instructions** block (replace real secrets/signing keys with placeholders).
3. Implement fixes and run automated privilege-escalation and cross-tenant tests.
