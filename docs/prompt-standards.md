# Prompt, Security, and Quality Standards

This document defines both the **structural standard** for every prompt in IronByte Prompts and the **engineering, security, and quality rules** that every prompt must uphold.

---

## Part 1: Required Prompt Schema

Every Markdown file under `prompts/` must follow this exact section order:

```markdown
# Prompt Title

## Metadata
- ID: IB-<CATEGORY>-<NUMBER>
- Category: <Category Name>
- Difficulty: <Beginner | Intermediate | Advanced>
- Version: <SemVer, e.g., 1.0.0>
- Compatible AI tools: <Supported assistants>
- Last updated: <YYYY-MM-DD>

## Objective
## When to use
## Required context
## Instructions
## Expected output
## Validation checklist
## Limitations
## How to use
```

### Naming and Content Rules

- Use lowercase kebab-case filenames (e.g., `api-security.md`).
- Keep `## Instructions` completely copy-ready and free of personal information, real secrets, or proprietary code.
- Never publish empty, stub, or placeholder-only prompt files. Planned prompts belong in the [README Roadmap](../README.md#project-roadmap).

---

## Part 2: Security & Engineering Standards

Because this repository provides instructions for AI coding assistants, every prompt and review guideline must enforce rigorous defensive practices across the software lifecycle.

### 1. Secure Coding & Input Validation

- Validate all untrusted inputs on the server (types, lengths, ranges, formats, and allowlisted values).
- Never trust client-side validation as a security boundary.
- Reject unexpected fields and avoid mass-assignment vulnerabilities by using explicit DTOs/schemas.

### 2. SQL Injection & Database Security

- Always use parameterized queries or safe ORM bindings; never build SQL or NoSQL queries via string concatenation or interpolation.
- Allowlist dynamic identifiers (table/column names, sort directions) explicitly.
- Apply least-privilege database accounts, version-controlled reversible migrations, transactions for atomic operations, and explicit constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`).

### 3. XSS & CSRF Protection

- Prevent Cross-Site Scripting (XSS) through context-aware output encoding and safe framework templating; avoid raw HTML injection (`innerHTML`, `dangerouslySetInnerHTML`, sanitization bypasses) for untrusted data.
- Enforce Cross-Site Request Forgery (CSRF) protections (anti-CSRF tokens, `SameSite` cookie attributes, origin validation) for cookie-authenticated state-changing endpoints.
- Configure restrictive `Content-Security-Policy` and security headers where applicable.

### 4. Authentication & Authorization

- Separate authentication (who the user is) from authorization (what they are allowed to do).
- Use standard, proven password hashing (Argon2id or appropriately configured bcrypt); never store or log plaintext passwords.
- Enforce authorization on the backend for every protected action and verify object ownership/tenant boundaries to prevent IDOR/BOLA.
- Validate JWT signatures, issuer, audience, expiration, and allowed algorithms; never accept unsigned (`alg: none`) or unverified tokens.

### 5. Secrets Management & Configuration

- **Never hardcode** passwords, API keys, JWT secrets, database credentials, OAuth client secrets, private keys, or production credentials in source code or prompts.
- **Important distinction — constants vs. secrets**: Legitimate business or technical constants (e.g., mathematical constants, protocol timeouts, pagination defaults, immutable enumerations) are **not** automatically security vulnerabilities.
- **Environment variables vs. secrets managers**: Environment variables are useful for non-secret configuration and local development, but production secrets should be stored and rotated using an appropriate secrets manager (such as AWS Secrets Manager, HashiCorp Vault, Azure Key Vault, or GCP Secret Manager) when available.
- Validate required configuration at startup and fail securely if critical config is missing.

### 6. API Security

- Enforce authentication, authorization, rate limiting, request size limits, timeouts, and consistent DTO filtering.
- Prevent Server-Side Request Forgery (SSRF) by validating outbound URLs, blocking internal/metadata IP ranges, and restricting redirects.
- Configure explicit CORS policies; avoid wildcard origins with credentials.

### 7. Dependency & Supply-Chain Security

- Prefer actively maintained packages, use lockfiles, and review vulnerability advisories before adopting or upgrading dependencies.
- Remove unused packages and avoid untrusted or typosquatted dependencies.

### 8. Secure Configuration, Error Handling & Logging

- Disable debug modes, stack traces, and development-only endpoints in production.
- Return structured, safe error messages to clients without leaking internal paths, SQL errors, or stack traces.
- Use structured logging with correlation IDs, but **never expose sensitive information in logs** (redact passwords, tokens, API keys, session cookies, and sensitive personal data).

### 9. Testing, Code Review & Verification Integrity

- **Never claim that generated code is secure without testing and verification.**
- **Never recommend disabling security checks, linters, or tests to make a build pass.**
- Verify changes with unit, integration, regression, and authorized security tests before declaring success.

### 10. Authorized Security Testing Only

- All security review and testing prompts in this repository are strictly for **defensive development and authorized testing** on systems you own or have explicit written authorization to assess.
