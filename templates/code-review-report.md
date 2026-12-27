# Code Review Report Template

Standardized output structure for peer reviews and AI-assisted code reviews (used with [code-review.md](../prompts/01-software-engineering/code-review.md)).

---

## Review Metadata

- **Target**: `[PR #, branch name, or commit range]`
- **Files Reviewed**: `[List reviewed files]`
- **Review Scope**: `[Full diff | Security-focused | Performance-focused]`

## Summary Verdict

- **Status**: `[Approve | Approve with Minor Comments | Request Changes]`
- **Overall Risk**: `[Low | Medium | High]`
- **Summary**: [2–4 sentences summarizing correctness, architecture fit, and key risks.]

## Findings

### Blocker / Critical
> Issues that must be fixed before merging (bugs, security flaws, data loss risks, missing auth checks).

- **[File:Line]** — [Issue description]
  - **Why it matters**: [Impact]
  - **Suggested fix**: [Concrete recommendation]

### Major
> Significant maintainability, performance, or error-handling concerns.

- **[File:Line]** — [Issue description]

### Minor / Nitpicks
> Clarity, naming, or non-blocking polish suggestions.

- **[File:Line]** — [Suggestion]

## Verification Check

- **Tests reviewed**: `[Yes / Missing coverage for ...]`
- **Secrets / config check**: `[Pass / Issues found]`
- **Remaining unknowns**: `[Anything not verifiable from the diff alone]`
