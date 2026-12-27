# CI/CD Pipeline Security & Reliability Review

## Metadata
- ID: IB-OPS-002
- Category: DevOps
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Audit CI/CD workflows (GitHub Actions, GitLab CI, etc.) to enforce least-privilege token permissions, supply-chain safety, secret protection, reliable quality/security gates, and safe deployment approvals.

## When to use
- Creating or reviewing `.github/workflows/*.yml`, `.gitlab-ci.yml`, or Jenkinsfiles.
- Securing public/open-source repositories against `pull_request_target` or untrusted script execution risks.
- Adding automated testing, linting, and security scanning gates without overcomplicating the pipeline.

## Required context
- **CI/CD platform & workflow files**: Complete YAML workflow definitions.
- **Repository visibility & deploy targets**: Public vs. private repo, cloud/registry targets, environments.

## Instructions

````text
ROLE: PRINCIPAL DEVSECOPS & CI/CD ARCHITECT

Audit the provided CI/CD pipeline configuration for supply-chain security, secret hygiene, reliability, and maintainability.

PIPELINE CONTEXT:
- CI Platform & Repo Visibility: [e.g., GitHub Actions, Public Repo / GitLab CI, Private Repo]
- Workflow File(s):
[Paste YAML workflow files]

AUDIT AREAS:
1. Least-Privilege Permissions & Trigger Safety:
   - Enforce explicit minimal `permissions:` (e.g., `contents: read`) rather than broad default write tokens.
   - Flag dangerous triggers like `pull_request_target` checking out untrusted fork PR code with secrets access, or script injection via `${{ github.event.* }}` inside `run:` blocks.
2. Supply-Chain & Action Integrity:
   - Check third-party actions/images: prefer verified publishers, pin versions (commit SHA or strict tag policy), and verify lockfile-based installs (`npm ci`, `pip --require-hashes` / lockfiles).
   - Never pipe unverified remote curl scripts directly into a shell (`curl ... | sh`).
3. Secrets & Deployment Guardrails:
   - Confirm secrets are never echoed, logged, or passed to PR builds from untrusted forks.
   - Recommend OIDC/federated short-lived credentials over long-lived static cloud keys where supported.
   - Require protected environments / human approval gates for production deployments.
4. Quality & Security Gates:
   - Ensure unit/integration tests, linting, type checking, dependency vulnerability checks, and build verification run BEFORE deployment.
   - Never advise `continue-on-error: true` on security or test gates just to get green builds.
5. Maintainability & Speed:
   - Identify unnecessary complexity, missing dependency caching, or missing `concurrency` cancellation on rapid pushes.

OUTPUT:
1. Critical / High Security Risks in Pipeline
2. Reliability & Maintainability Improvements
3. Revised Workflow YAML (minimal, clean, well-commented)
4. Verification Steps (how to test workflow changes safely)
````

## Expected output
A prioritized CI/CD security and reliability audit, revised workflow YAML with least-privilege permissions and injection-safe handling, and safe testing instructions.

## Validation checklist
- [ ] Workflow defines explicit minimal `permissions` (read-only unless write is strictly needed).
- [ ] No untrusted PR context (`github.event.issue.title`, PR branch names, commit messages) is interpolated directly into shell `run:` commands.
- [ ] Tests, linters, and security checks run and fail the build on error.
- [ ] Production deployments use protected environments/approvals and short-lived credentials where available.

## Limitations
- Workflow YAML review cannot verify GitHub/GitLab repository settings (branch protection rules, environment reviewers, or OIDC trust policies); verify those in the platform UI.

## How to use
1. Paste your workflow YAML files into **Instructions**.
2. Apply minimal permissions and test changes in a feature-branch PR before merging to `main`.
