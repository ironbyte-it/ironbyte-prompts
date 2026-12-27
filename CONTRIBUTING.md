# Contributing to IronByte Prompts

Thank you for contributing to **IronByte Prompts**! Our goal is to maintain a practical, technically accurate, security-first library of AI prompts for software engineers, students, and builders.

> "Don't let AI replace your engineering skills. Use AI to strengthen them."

Before submitting a change, please review our [Prompt Standards](docs/prompt-standards.md) and [Prompt Writing Guide](docs/prompt-writing-guide.md).

## Ways to Contribute

- **Add a new prompt** in one of the existing categories under `prompts/`.
- **Improve an existing prompt** by clarifying instructions, fixing technical inaccuracies, or expanding validation checklists.
- **Add real-world examples** under `examples/` showing before/after code or prompt execution workflows.
- **Improve documentation** under `docs/` or report broken links and unclear guidance.

## Contribution Workflow

1. **Check existing content** to avoid duplicating an existing prompt.
2. **Fork and branch** from `main` using a descriptive branch name (e.g., `feat/add-graphql-security-prompt` or `docs/clarify-context-guide`).
3. **Follow the standard prompt format** defined in [Prompt Standards](docs/prompt-standards.md). Every file in `prompts/` must include all required sections and metadata fields.
4. **Verify your changes locally**:
   - Check that all Markdown headings, code fences, and relative links are valid.
   - Ensure no secrets, personal information, or proprietary code are included.
   - Ensure no prompt recommends bypassing security controls or skipping tests.
5. **Open a Pull Request** using the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).

## Required Prompt Structure

Every prompt submitted under `prompts/<category>/<prompt-name>.md` must contain:

1. `# Prompt Title`
2. `## Metadata` (`ID`, `Category`, `Difficulty`, `Version`, `Compatible AI tools`, `Last updated`)
3. `## Objective`
4. `## When to use`
5. `## Required context`
6. `## Instructions`
7. `## Expected output`
8. `## Validation checklist`
9. `## Limitations`
10. `## How to use`

## Quality & Security Rules for Contributors

- **No empty or placeholder prompts**: Only submit complete, ready-to-use prompts. Unimplemented ideas belong in the roadmap or an issue, not as empty files.
- **No hardcoded secrets**: Never include real credentials, tokens, or private URLs.
- **No unsafe recommendations**: Never instruct the AI to disable linters, delete failing tests, skip input validation, or run destructive commands without approval.
- **Authorized security testing only**: Any security prompt must explicitly scope testing to authorized systems.
- **Tool-agnostic by default**: Avoid locking prompts to a single vendor unless the prompt explicitly targets a specific tool's capability.

## Code of Conduct & Tone

Be constructive, clear, and focused on engineering accuracy. Review feedback targets clarity, correctness, safety, and maintainability.
