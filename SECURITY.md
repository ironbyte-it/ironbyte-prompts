# Security Policy

## Scope and Responsible Use

**IronByte Prompts** is an open-source library of AI prompt engineering templates for software engineering, architecture, testing, DevOps, performance, and defensive application security.

All security-related prompts in this repository are strictly intended for:

- Defensive software development and secure code review.
- Authorized security assessments on systems you own or have explicit written permission to test.
- Educational analysis of common vulnerability classes (such as OWASP Top 10 and OWASP API Security Top 10).

Do **not** use any prompt in this repository to conduct unauthorized testing, exploitation, credential harvesting, or disruption of third-party systems.

## Secret Hygiene

This repository contains documentation and prompt templates only. Contributors must **never** include:

- Real API keys, passwords, tokens, private keys, or connection strings.
- Internal hostnames, private IP addresses, or production environment details.
- Personal data, client names, or proprietary source code in examples.

Use clearly synthetic placeholders (such as `[API_ENDPOINT]` or `example.invalid`) in all examples and templates.

## Reporting a Security or Safety Issue

If you discover a security flaw in a prompt (for example, an instruction that encourages insecure defaults, credential leakage, hardcoded secrets, or unsafe command execution) or a repository automation issue:

1. **Do not** open a public issue if the report involves sensitive data or an exploitable workflow risk in this repository.
2. Report the issue privately via GitHub Security Advisories on `https://github.com/ironbyte-it/ironbyte-prompts/security/advisories/new` (or contact the maintainer at `ironbyte-it` on GitHub).
3. Include:
   - The affected file path and section.
   - A clear description of the unsafe guidance or workflow flaw.
   - Recommended remediation.

## Maintainer Commitments

- Security-relevant prompt flaws are prioritized over new features.
- No prompt may advise disabling authentication, authorization, TLS verification, input validation, or automated tests to make a build pass.
- Generated code must never be claimed as "secure" without verification and testing.
