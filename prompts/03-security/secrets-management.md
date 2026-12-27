# Secrets Management & Configuration Hygiene

## Metadata
- ID: IB-SEC-005
- Category: Security
- Difficulty: Beginner
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Eliminate hardcoded credentials and insecure configuration patterns from source code, CI pipelines, and containers—while correctly distinguishing genuine secrets from benign engineering constants and recommending secret managers where appropriate.

## When to use
- Auditing a codebase or pull request for hardcoded API keys, passwords, JWT secrets, or connection strings.
- Designing startup configuration validation and `.env.example` templates.
- Preparing a student or production project for open-source publication or deployment.

## Required context
- **Target files**: Configuration modules, environment files, Dockerfiles, CI workflows, or suspicious constants flagged by scanners.
- **Runtime environment**: Local dev, Docker, cloud platform, or CI/CD provider.

## Instructions

````text
ROLE: SECURITY & CONFIGURATION ENGINEER

Audit the provided code and configuration files for secrets management and configuration hygiene.

CONTEXT:
- Runtime / Hosting Environment: [e.g., Local Docker, GitHub Actions, AWS/GCP/Azure, VPS]
- Files / Config Snippets:
[Paste config loaders, source files, Dockerfiles, or scanner findings — REDACT any real secret values before pasting]

EVALUATION RULES:
1. Identify True Secrets & Sensitive Config:
   - Passwords, API keys, JWT/signing secrets, DB credentials, OAuth client secrets, private keys, webhook secrets, SMTP/cloud credentials, and environment-specific internal URLs.
   - Check `.env` files, frontend environment bundles (which expose values publicly!), Docker `ENV`/`ARG`/`COPY`, and CI logs.
2. Distinguish Constants from Vulnerabilities (CRITICAL):
   - Do NOT flag legitimate mathematical constants, protocol values, pagination limits, retry counts, timeouts, or immutable domain enums as security vulnerabilities.
   - Distinguish centralized, documented defaults from scattered, mutable business rules.
3. Recommend Appropriate Storage & Validation:
   - Use environment variables for non-secret config and local development (with `.env` in `.gitignore` and a clean `.env.example`).
   - Recommend an appropriate secrets manager (e.g., cloud secret manager, Vault, or CI encrypted secrets) for production secrets and rotation when available.
   - Require strict startup configuration validation (fail fast and securely if required secrets are missing or weak).
4. Remediation & Rotation Guidance:
   - If a real secret was ever committed to Git history, warn that removing it from HEAD is insufficient—it must be rotated/revoked immediately.

OUTPUT:
1. Confirmed Secret / Config Exposures (Severity, Location, Why it's risky, Fix)
2. False Positives / Acceptable Constants (Explain why they are safe to keep)
3. Startup Config Validation Pattern (Code example for the project's stack)
4. Checklist for `.gitignore`, `.env.example`, Containers, and Secret Rotation
````

## Expected output
A clear separation of real secret exposures vs. benign constants, concrete configuration refactoring with fail-fast startup validation, and rotation/hygiene guidance.

## Validation checklist
- [ ] Zero real credentials, tokens, private keys, or internal prod endpoints exist in source or Git-tracked config.
- [ ] `.env` is ignored in `.gitignore` and `.env.example` contains only safe placeholder values.
- [ ] Frontend build configs contain zero server-side secrets.
- [ ] Application fails fast at startup when required secrets are missing.
- [ ] Any previously committed secret has been rotated/revoked at the provider.

## Limitations
- Prompt-based review cannot scan full Git commit history; pair it with automated secret scanners (e.g., `gitleaks`, `trufflehog`, or GitHub secret scanning).

## How to use
1. **Never paste live secrets into an AI prompt.** Replace real values with placeholders like `REDACTED_KEY` or inspect scanner output with redacted snippets.
2. Run this prompt on your config modules, `Dockerfile`, and CI workflows before publishing or deploying.
