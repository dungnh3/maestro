# Maestro

A local multi-agent orchestration platform. It connects to and coordinates the AI agent harnesses already installed on the user's machine (Claude Code, Codex, Antigravity, and others added later).

## Current status

Conventions only. No technology stack has been chosen and no application has been scaffolded. Do not pick a stack, scaffold, or write production code until the maintainer decides to, and that decision is recorded as an ADR in `docs/adr/`.

## Working principles

- **Language**: talk to the maintainer in Vietnamese. Write source code, comments, commit messages, issues, and technical docs in English.
- **Simplicity first**: prefer the simplest design that works. Keep it maintainable and extensible, but don't build for hypothetical needs.
- **Don't decide alone**: any significant decision (technology, architecture, public interfaces, dependencies, scope) goes to the maintainer first. Propose with a recommendation; don't act on it until agreed.
- **Record what was agreed**: once a decision is agreed, record it so other agents can continue the work. Architectural decisions go in `docs/adr/`; domain terms go in `GLOSSARY.md` (see `docs/agents/domain.md`).
- **One skill per phase**: use only the skill that fits the current phase of work (research, design, planning, implementation, review). Don't chain skills the task doesn't need.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues for `dungnh3/maestro`, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root, created lazily when terms or decisions are resolved. See `docs/agents/domain.md`.
