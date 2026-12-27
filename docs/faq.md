# Frequently Asked Questions (FAQ)

## Which prompt should I start with?

- If you want an AI assistant to act as a disciplined engineering partner across an ongoing codebase, start with [master-senior-engineer.md](../prompts/01-software-engineering/master-senior-engineer.md).
- If you have one specific bug or feature to investigate right now, start with [problem-solving.md](../prompts/01-software-engineering/problem-solving.md).
- If you want strict security and anti-hardcoding rules active throughout an AI coding session, attach [security-master-rules.md](../prompts/03-security/security-master-rules.md) as system/project instructions.

## Why do many prompts include a "STOP AND WAIT FOR APPROVAL" gate?

AI coding assistants often jump straight into rewriting files before confirming the root cause or architectural constraints. An explicit approval gate forces the assistant to present its diagnosis, proposed changes, risks, and verification plan first—preventing costly regressions and wasted iterations.

If you are working in an interactive chat and prefer a single-pass review rather than edits, simply state: *"Analyze only; do not modify files."*

## Which AI tools are supported?

All prompts are written in plain, vendor-neutral Markdown and work across ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, and terminal-based coding agents. Prompts that involve file inspection or running tests naturally perform best in IDE or CLI agents with repository access, while chat-only models work great when you paste the relevant code snippets and logs.

## My codebase is huge. How do I avoid hitting context limits?

Use [context-engineering.md](../prompts/02-ai-assisted-development/context-engineering.md) to package only the relevant files, entrypoints, schemas, error logs, and architectural constraints. Avoid dumping unrelated directories into the prompt.

## Are hardcoded constants always security issues?

No. Passwords, API keys, tokens, private keys, and environment-specific credentials must never be hardcoded. However, legitimate mathematical constants, protocol values, pagination limits, and immutable domain enums are normal engineering constants—not vulnerabilities. See [Prompt Standards](prompt-standards.md#5-secrets-management--configuration) for details.

## Can I use the security prompts for penetration testing?

Only on systems you own or have explicit written authorization to test. All security prompts in IronByte Prompts are designed for defensive engineering, code review, and authorized verification.

## How can I contribute a new prompt?

Read [CONTRIBUTING.md](../CONTRIBUTING.md) and [Prompt Standards](prompt-standards.md), validate your Markdown and relative links, and submit a pull request using the repository template.
