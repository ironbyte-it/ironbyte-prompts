# Prompt Execution Examples

Step-by-step examples showing how to fill in placeholders and interpret the structured response from IronByte prompts.

---

## Walkthrough: Running `problem-solving.md` on an Auth Token Bug

### Step 1: Fill in the Task Context

Using [problem-solving.md](../prompts/01-software-engineering/problem-solving.md), replace the placeholders with sanitized, concrete facts:

```text
OBJECTIVE:
Fix unexpected 401 Unauthorized responses occurring 5 minutes after user login despite a 60-minute refresh flow.

PROJECT CONTEXT:
Node.js 20, Express 4, TypeScript, Redis session store, JWT access tokens.

RELEVANT FILES:
- src/middleware/authenticate.ts
- src/services/tokenService.ts
- src/config/auth.ts

CURRENT BEHAVIOR:
Access tokens fail validation after 5 minutes, and POST /auth/refresh returns 401 "Invalid token family".

ERRORS & LOGS:
[AuthMiddleware] JWT expired at 2026-12-27T10:05:00Z
[RefreshService] Token family mismatch for user_id=4821

EXPECTED BEHAVIOR:
Expired access tokens should trigger a single successful refresh within the 7-day refresh window; concurrent tab requests should not invalidate the active token family.

CONSTRAINTS:
- Keep existing API routes (/auth/login, /auth/refresh).
- Do not disable refresh-token rotation or token family revocation.

ACCEPTANCE CRITERIA:
- Concurrent refresh requests from two browser tabs do not falsely revoke a legitimate session.
- Reusing an already-rotated refresh token after the grace window still revokes the token family.
- Integration tests pass.
```

### Step 2: Review Phase 1 & Phase 2 Output (Before Approval)

The AI will pause at **Phase 2 — Technical Proposal** and report:
- **Root cause**: Two parallel frontend requests both attempted to rotate the same single-use refresh token without an atomic lock or short replay-grace window, triggering reuse detection.
- **Proposed solution**: Add a Redis atomic lock / short idempotent grace window (or serialized client refresh) while preserving reuse revocation outside that window.
- **Risks & testing strategy**: Race condition regression tests with `Promise.all` against `/auth/refresh`.

### Step 3: Approve and Verify

Only after you review and approve Phase 2 does the AI implement the change and run tests. Always execute the reported verification commands yourself before merging.
