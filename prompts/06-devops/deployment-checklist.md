# Production Deployment Readiness Checklist

## Metadata
- ID: IB-OPS-003
- Category: DevOps
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Validate that an application release, configuration change, and database migration are genuinely ready for deployment—with verified tests, rollback procedures, health checks, observability, and zero unsafe production shortcuts.

## When to use
- Preparing a major release, infrastructure change, or database schema migration for staging or production.
- Running a pre-launch go/no-go checklist as a solo builder, student team, or engineering squad.

## Required context
- **Release scope**: Summary of code, config, and database changes going out.
- **Target environment**: Hosting/orchestration setup, database, reverse proxy/CDN.
- **Verification status**: Which tests, builds, and scans have already passed.

## Instructions

````text
ROLE: SITE RELIABILITY & RELEASE ENGINEER

Evaluate deployment readiness for the upcoming release and produce a concrete, actionable go/no-go checklist plus rollback plan.

RELEASE CONTEXT:
- Application & Hosting Stack: [e.g., FastAPI + Postgres on Docker / Next.js + Vercel + Supabase]
- Changes in This Release: [Code features, env var changes, DB migrations, dependency updates]
- Tests & Checks Already Executed: [List actual observed passes/failures]

READINESS EVALUATION AREAS:
1. Configuration & Secrets:
   - Required env vars / secrets provisioned in the target secrets manager (never hardcoded).
   - Debug mode disabled (`DEBUG=false`), development-only endpoints removed, CORS origins restricted.
2. Database & Migration Safety:
   - Backup verified before schema changes.
   - Migrations are reversible or have a tested expand-and-contract plan; no unexpected table locks.
3. Security & Access Control:
   - TLS/HTTPS enforced, secure cookie flags enabled, rate limits active, latest dependency advisories reviewed.
4. Reliability & Observability:
   - Health/readiness checks wired, timeouts configured on outbound calls, structured logs active (with sensitive fields redacted), error alerting ready.
5. Rollback & Verification Plan:
   - Exact post-deploy smoke checks (non-destructive) and step-by-step rollback procedure if health checks or error rates fail.

RULES:
- Mark any unverified item as `UNVERIFIED — ACTION REQUIRED` rather than assuming it is ready.
- Never approve deploying with failing tests, bypassed security controls, or unbacked-up destructive migrations.

OUTPUT:
1. Release Risk Assessment (`Low | Medium | High`) & Go/No-Go Blockers
2. Tailored Pre-Deploy Checklist
3. Post-Deploy Smoke Verification Steps
4. Step-by-Step Rollback Procedure
````

## Expected output
A tailored release risk assessment highlighting Go/No-Go blockers, an actionable pre-deploy checklist, non-destructive post-deploy smoke checks, and a clear rollback procedure.

## Validation checklist
- [ ] Database backup is confirmed before running production migrations.
- [ ] All required new environment variables/secrets exist in target environment config.
- [ ] Debug flags are disabled and production tests/scans passed.
- [ ] Rollback procedure has been reviewed by the release owner before deploying.

## Limitations
- An AI checklist cannot confirm live cloud dashboard state, DNS records, TLS certificate expiry, or backup integrity; verify those directly in your infrastructure tools.

## How to use
1. Summarize the changes in your release (especially env vars, migrations, and new dependencies).
2. Run **Instructions**, resolve every `UNVERIFIED — ACTION REQUIRED` blocker, and keep the rollback steps open during deployment.
