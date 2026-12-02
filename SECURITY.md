# Security policy

The Adobe Products Agent Skill gives Claude Code, Codex and other coding agents the documentation for eleven Adobe product areas, with example code. It is Markdown pages and example code: the skill runs none of the code itself, sends nothing anywhere, and has no analytics, telemetry or tracking.

## Supported versions

The latest commit on the default branch is supported.

## Reporting a vulnerability

Report a vulnerability privately through this repository's [Security tab](https://github.com/LevyBytes/AI-SKILL-adobe-products/security/advisories/new) ("Report a vulnerability"). This keeps the report private until a fix is ready.

Include what you observed and why it is a security problem, the page or script and the prompt or command that reproduce it, the commit you installed (`git rev-parse --short HEAD` in the skill's folder), your agent and its version, and your operating system.

Keep working exploits, and files made to trigger a problem, out of public issues; send them only in the private report. A bug with no security risk is welcome as a normal [issue](https://github.com/LevyBytes/AI-SKILL-adobe-products/issues/new).

## Software design

- **Pages are read as text.** Installing or loading the skill runs nothing: an agent reads `SKILL.md` and the reference pages as text when a task calls for them. A page that tells an agent to send your data somewhere, to turn off its permission prompts, or to run a command without showing it to you is in scope for a report.
- **Commands in pages are examples.** Your agent runs a command or code from a page only through its own tools, as its permission settings allow.
- **Examples are not run.** The code files under `references/` are examples from Adobe's documentation, for the agent to read and adapt. Some Firefly, Photoshop and Premiere Pro examples call Adobe's web services when someone runs them.
