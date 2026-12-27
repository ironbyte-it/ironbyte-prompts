# Dockerfile & Container Security Review

## Metadata
- ID: IB-OPS-001
- Category: DevOps
- Difficulty: Intermediate
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Audit `Dockerfile`, `.dockerignore`, and `compose.yml` configurations to enforce least-privilege non-root execution, multi-stage minimal images, pinned dependencies, zero baked-in secrets, and production-safe resource limits.

## When to use
- Preparing a containerized application for production deployment.
- Reviewing PR changes to a `Dockerfile`, `docker-compose.yml`, or `.dockerignore`.
- Reducing container image size, build times, and CVE surface area.

## Required context
- **Container files**: `Dockerfile`, `.dockerignore`, `docker-compose.yml` (if used).
- **Application runtime**: Language/framework, build command, listening port, and required runtime dependencies.

## Instructions

````text
ROLE: SENIOR DEVOPS & CONTAINER SECURITY ENGINEER

Review the provided container configuration for security, build reproducibility, image size, and operational reliability.

CONTAINER FILES:
- Application Type & Runtime: [e.g., Node 20 API / Python 3.12 FastAPI / Go binary]
- Dockerfile:
[Paste Dockerfile]
- .dockerignore:
[Paste .dockerignore or state "missing"]
- Compose / Runtime Config (if any):
[Paste compose file — redact secrets]

MANDATORY AUDIT CHECKLIST:
1. User & Privilege Hardening:
   - Flag containers running as `root`; add a dedicated non-root `USER` with minimal filesystem permissions.
   - Check Compose/runtime flags: disallow `privileged: true`, review added Linux capabilities (`cap_drop: [ALL]`), and consider `read_only` rootfs where practical.
2. Base Image & Reproducibility:
   - Replace `:latest` tags with pinned minor/patch versions (or digest pins) on minimal trusted base images (e.g., `-slim`, `alpine`, or `distroless` where compatible).
   - Recommend multi-stage builds to keep compilers, package managers, and dev tools out of the final runtime image.
3. Secrets & Build Context Hygiene:
   - Ensure secrets, `.env` files, `.git`, SSH keys, and `node_modules`/caches are NEVER copied into images (verify `.dockerignore`).
   - Flag secrets passed via `ENV` or `ARG` (which remain visible in image layers/history); recommend runtime secret injection or Docker secrets / secret manager.
4. Networking, Ports & Resource Limits:
   - Expose only required ports; avoid exposing internal database/cache ports publicly in production Compose files.
   - Verify `HEALTHCHECK`, graceful `SIGTERM` handling (proper `ENTRYPOINT`/`CMD` exec form), and CPU/memory resource limits.
5. Vulnerability Scanning:
   - Recommend container image scanning (e.g., Trivy, Docker Scout, Grype) in CI before pushing images.

OUTPUT:
1. Security & Reliability Findings (Severity + Explanation)
2. Hardened `Dockerfile` & `.dockerignore` (minimal, production-ready)
3. Verification Commands (build, non-root user check, image scan)
````

## Expected output
A severity-ranked container audit, hardened multi-stage `Dockerfile` and `.dockerignore`, and local verification commands (image build, `whoami` user verification, and CVE scan command).

## Validation checklist
- [ ] Runtime container runs as a non-root user (`docker run --rm <image> id` shows non-zero UID).
- [ ] Base image versions are pinned (no `:latest`).
- [ ] `.dockerignore` excludes `.git`, `.env*`, tests, and local caches.
- [ ] Zero secrets exist in `Dockerfile` `ARG`/`ENV` or image history (`docker history`).
- [ ] Image builds cleanly and passes container vulnerability scanning.

## Limitations
- Static `Dockerfile` review cannot detect vulnerabilities inside upstream OS packages or language dependencies—always scan built images with a CVE scanner.

## How to use
1. Paste your `Dockerfile`, `.dockerignore`, and any `compose.yml` into **Instructions**.
2. Build the updated image locally and test startup, health checks, and non-root file permissions before pushing.
