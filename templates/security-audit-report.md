# Security Audit Report Template

Structured template for defensive code audits and authorized security reviews (paired with [security-master-rules.md](../prompts/03-security/security-master-rules.md) and [security-testing.md](../prompts/05-testing-qa/security-testing.md)).

---

## Engagement & Scope

- **System / Repository**: `[Project name]`
- **Scope Reviewed**: `[Files, endpoints, containers, or workflows inspected]`
- **Authorization Confirmation**: `[Internal codebase / Authorized assessment only]`
- **Audit Date**: `[YYYY-MM-DD]`

## Executive Summary

- **Critical**: `[count]` | **High**: `[count]` | **Medium**: `[count]` | **Low**: `[count]`
- **Key Takeaway**: [High-level posture summary and most urgent remediation priorities.]

## Detailed Findings

### [FINDING-001] [Short Title]

- **Severity**: `[Critical | High | Medium | Low | Informational]`
- **Category**: `[e.g., Broken Access Control / SQL Injection / Secrets Exposure]`
- **Location**: `[file/path:line or endpoint]`
- **Observation**: [Exact vulnerable pattern or misconfiguration observed in inspected code/config.]
- **Risk / Impact**: [What an attacker could achieve if exploited.]
- **Remediation**: [Concrete, minimal secure fix.]
- **Verification**: [Test case or check required to confirm remediation.]

## Verification & Limitations

- **Checks Executed**: `[Static review | Dependency audit | Security unit/integration tests]`
- **Unverified Areas**: [Components, runtime environments, or external dependencies not inspected]
- **Next Steps**: [Prioritized remediation roadmap]
