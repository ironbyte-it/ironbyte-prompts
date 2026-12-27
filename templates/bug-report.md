# Bug Report Template

Use this template to document software defects clearly before debugging manually or passing context to an AI engineering prompt (such as [problem-solving.md](../prompts/01-software-engineering/problem-solving.md)).

---

## Summary

- **Title**: [Short, specific description of the defect]
- **Severity**: [Critical | High | Medium | Low]
- **Environment**: [Local | Staging | Production — OS, runtime, browser/client version]
- **Component / Service**: [Affected module, API endpoint, or UI view]

## Current Behavior

[Describe exactly what happens right now, including HTTP status codes, UI symptoms, or corrupted state.]

## Expected Behavior

[Describe what should happen according to requirements or existing tests.]

## Steps to Reproduce

1. [Precondition or test user role — no real credentials]
2. [Action taken]
3. [Observed failure]

## Error Messages & Logs

```text
[Paste relevant stack traces, sanitized logs, or console output. Redact tokens, passwords, and personal data.]
```

## Relevant Files & Recent Changes

- **Files**: `[path/to/file]`
- **Recent commits / deployments**: `[commit hash or release version if known]`

## Acceptance Criteria for the Fix

- [ ] [Specific condition proving the bug is resolved]
- [ ] [Regression test added covering the failure mode]
- [ ] [No security or performance regressions introduced]
