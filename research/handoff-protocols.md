# Handoff formats and protocols across Harnesses

Research for issue #3. Facts only, no design. Terms follow `GLOSSARY.md`.
Checked 2026-12-15 against: Claude Code 2.1.345, Codex CLI 0.172.0, Antigravity CLI (`agy`) 1.5.29, Gemini CLI 0.73.0.
"Observed" means checked by running the locally installed CLI. **[unverified]** marks claims with no primary source found.

## Summary

| Mechanism | Carries | Loses | Claude Code | Codex | Antigravity | Maturity |
| --- | --- | --- | --- | --- | --- | --- |
| Prompt stuffing (headless run with a composed prompt) | Whatever the sender writes: goal, plan, decisions, diff | Everything not written down; tool history; the receiver's reply comes back as text only | `claude -p`, `--output-format stream-json` | `codex exec` | `agy -p`, `--output-format stream-json` | Stable in all three |
| Shared files (`AGENTS.md`, plan files in the repo) | Durable instructions and any plan/decision doc both sides read | Conversation, reasoning, in-flight state; no standard plan-file format | Reads `AGENTS.md` only if no `CLAUDE.md` exists | Native `AGENTS.md` | Native `AGENTS.md` / `GEMINI.md` | `AGENTS.md` is a Linux Foundation (AAIF) standard; plan files are ad hoc |
| Transcript / session import | User and assistant text, tool calls as notes | Thinking blocks, subagent (sidechain) turns, model state | No import of other Harnesses' sessions | `/import` from Claude Code and Cursor (≤50 chats, ≤30 days) | No documented import or export | One-way, Codex only; formats are undocumented internals |
| MCP | Tool calls and results (plus resources, prompts) | Agent loop, session, plan; it is tool-shaped, not agent-shaped | Client; `claude mcp serve` server | Client only in 0.172 | Client | Mature, widely adopted |
| ACP (Agent Client Protocol) | Editor ↔ agent session: prompts, streamed updates, tool calls, permissions; `session/load` replays one agent's own history | No cross-agent session transfer; it connects a client to one agent | Adapter (`claude-agent-acp`) | Adapter (`codex-acp`) | Native server: `agy acp` | Schema v1.38.0; adoption broad among CLIs |
| A2A (Agent2Agent) | Tasks, messages, artifacts, `contextId` between opaque agents | Internal tools and memory by design | None found | None found | None found | Spec v1.0 (LF/AAIF); no coding Harness among the three ships it |
| Vendor plugin: `openai/codex-plugin-cc` | Claude Code transcript → persistent Codex thread (`/codex:transfer`); task text (`/codex:rescue`); diff (`/codex:review`) | Reverse direction; the same lossy conversion as Codex import | Plugin host | Target | n/a | Official OpenAI plugin; one direction only |

Key gaps:

- No mechanism moves a Handoff in every direction between the three Harnesses. The only built-in session transfer is Claude Code → Codex.
- Nothing carries "decisions" or "plan" as a structured object. Each Harness has its own plan representation (Codex `turn/plan/updated` events, Antigravity plan artifacts, Claude Code plan mode); none is a shared format.
- ACP is the one protocol all three can speak today (one natively, two through adapters), but it drives one agent from a client; it does not hand context from agent to agent.
- A2A is the only spec built for agent-to-agent work, and none of the three Harnesses implements it.

## 1. Prompt stuffing

Every Harness has a non-interactive mode that takes a prompt and returns output. The sender composes goal, plan, decisions and artifact into the prompt.

- Claude Code: `claude -p`, `--output-format stream-json`, `--resume <id>`, `--fork-session` (observed, `claude --help`).
- Codex: `codex exec` "Run Codex non-interactively", `codex resume`, `codex fork` (observed, `codex --help`).
- Antigravity: `agy -p/--print`, `--output-format text|json|stream-json`, `--input-format stream-json`, `--json-schema`, `-r <id>` (observed, `agy --help`).

Carries only what is written. The receiver starts with a fresh context plus its own instruction files. Output returns as text or a JSON event stream; mapping it back into the sender is up to the caller.

## 2. Shared files

**`AGENTS.md`.** "AGENTS.md is now stewarded by the Agentic AI Foundation under the Linux Foundation" ([agents.md](https://agents.md/)). Listed supporters include Codex, Jules, Gemini CLI, Cursor, Zed, VS Code, GitHub Copilot; Claude Code and Antigravity are not on that list, but both document support:

- Claude Code reads `AGENTS.md` "in place of CLAUDE.md": if `CLAUDE.md` or `CLAUDE.local.md` exists, it reads "your CLAUDE.md files only" ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). `CLAUDE.md` can `@import` other files.
- Antigravity reads `AGENTS.md` or `GEMINI.md`, `.agents/AGENTS.md`, `.agents/rules/*.md` (one level deep), and globals under `~/.gemini/` ([Antigravity rules](https://www.antigravity.google/docs/rules/)).
- Codex: native (listed on agents.md).

**Plan files.** No cross-Harness standard. Each Harness keeps its own:

- Codex app-server emits `turn/plan/updated` and `item/plan/delta` and has `thread/goal/set|get` ([app-server protocol schema](https://github.com/openai/codex/tree/main/codex-rs/app-server-protocol/schema/typescript)).
- Antigravity keeps "implementation plans and walkthroughs" as user-facing artifact files ([Antigravity conversations](https://www.antigravity.google/docs/cli/conversations/)).
- Claude Code plan mode exists; where and in what format plans are persisted **[unverified]**.

A plan or decisions file committed to the repo is readable by all three, but only by convention; nothing enforces or parses it.

Carries: durable, reviewable text in git. Loses: conversation, reasoning, tool history, anything not written down.

## 3. Transcript and session export

| Harness | Storage | Resume/fork | Export | Import of others |
| --- | --- | --- | --- | --- |
| Claude Code | JSONL under `~/.claude/projects` (named by codex-plugin-cc and Codex's importer) | `--resume`, `--continue`, `--fork-session` | No documented export format **[unverified]** | None. Feature request for Codex import open, unofficial source |
| Codex | Local sessions under `~/.codex/sessions` (observed); `codex migrate-rollouts` moves them to "paginated thread history" | `codex resume`, `codex fork` | App-server `thread/read`, `thread/items/list`; `thread/inject_items` | `/import` from Claude Code and Cursor |
| Antigravity | SQLite, scoped to working directory | `/resume`, `-r`, `-c`, `/fork`, `/rewind` | "The page doesn't describe any export function" ([conversations](https://www.antigravity.google/docs/cli/conversations/)) | None documented |

**Codex `/import`** ([docs](https://learn.chatgpt.com/docs/import?site_locale=en)) maps settings → `config.toml`, instructions → `AGENTS.md`, skills and commands → skills, plus MCP config, hooks, subagents, project memories, and "Codex CLI imports up to 50 chats from the last 30 days." Source code ([`external-agent-migration/src/sessions`](https://github.com/openai/codex/tree/main/codex-rs/external-agent-migration/src/sessions)) shows what survives for a Claude Code session:

- Kept: `user` and `assistant` records; `text` blocks; `tool_use` and `tool_result` turned into text notes.
- Dropped: `thinking` blocks, records with `isMeta` or `isSidechain` (subagent turns). Unknown blocks become `[external unsupported block: …]`.
- An import ledger (`external_agent_session_imports.json`) prevents re-import. Sources supported: Claude Code (`cla`) and Cursor (`cur`).

Both on-disk formats are internal and undocumented; third-party converters (e.g. transession, codex-claude-transfer) exist and say so.

## 4. MCP

MCP servers offer **tools**, **resources** and **prompts**; extensions add Tasks (async long-running operations), Skills over MCP, MCP Apps ([spec 2026-07-28](https://modelcontextprotocol.io/specification/latest)). It is tool-shaped: the caller's model decides when to call; there is no notion of handing a session to another agent.

- Claude Code: client, and server via `claude mcp serve` ([docs](https://code.claude.com/docs/en/mcp)). Observed `tools/list` on 2.1.345 returns Claude Code's own tools (`Bash`, `Read`, `Edit`, `Write`, `Agent`, `Skill`, …), so a remote caller gets tools, not a conversation with Claude.
- Codex: client (`codex mcp add|list|…`). The older `codex mcp-server` subcommand is not in 0.172.0's CLI (observed; not in `cli/src/main.rs`). The app-server (marked "[experimental]") is the programmatic surface instead.
- Antigravity: client in App, CLI (`agy mcp`), IDE and SDK; stdio and Streamable HTTP ([docs](https://www.antigravity.google/docs/cli/mcp)). No MCP server mode found **[unverified]**.

Carries: one tool call's input and output. Loses: goal, plan, history, unless stuffed into tool arguments.

## 5. ACP (Agent Client Protocol)

JSON-RPC over stdio between a client (editor) and an agent ([agentclientprotocol.com](https://agentclientprotocol.com/)). Latest schema release v1.38.0, 2026-12-11 ([repo](https://github.com/agentclientprotocol/agent-client-protocol)).

- `session/new` takes `cwd` and MCP servers. `session/load` (optional capability `loadSession`) makes the agent "replay the entire conversation" as `session/update` notifications; `session/resume` resumes without replay ([session setup](https://agentclientprotocol.com/protocol/session-setup)). Sessions belong to one agent; the spec does not cover moving a session to another agent.
- Optional `sessionCapabilities.systemPrompt` lets a client inject system-level instructions.

Support ([agents list](https://agentclientprotocol.com/overview/agents)):

- Claude Code: adapter only, `zed-industries/claude-agent-acp` ("Use Claude Agent SDK from any ACP client"). The native-support request anthropics/claude-code#6686 was closed as `not_planned`.
- Codex: adapter only, `agentclientprotocol/codex-acp`.
- Antigravity: native server, `agy acp`, "ACP protocol version 1" ([docs](https://www.antigravity.google/docs/cli/acp/), [IDE page](https://www.antigravity.google/docs/ide/extensions/acp/)). The Antigravity IDE does not act as an ACP client for other agents.
- Gemini CLI: native, `gemini --acp`. Many others native (Copilot CLI, Junie, Kiro, OpenCode, Goose, …).

Carries: prompts (text, resources), streamed agent messages, tool calls, plans, permission requests, all within one agent's session. Loses: nothing within a session, but nothing crosses to a second agent except what the client re-sends as a prompt.

## 6. A2A (Agent2Agent)

Spec v1.0, under the Linux Foundation and the Agentic AI Foundation ([a2a-protocol.org](https://a2a-protocol.org/latest/)). Concepts: Agent Card (discovery), Task (stateful lifecycle), Message, Part (text/bytes/url/data), Artifact, `contextId` grouping related tasks ([key concepts](https://a2a-protocol.org/latest/topics/key-concepts/)). Agents are opaque: they do not share memory or tools.

Coding Harness adoption:

- Claude Code, Codex, Antigravity: no A2A server or client found in docs, CLI help, or nav **[absence unverified]**.
- Gemini CLI has `packages/a2a-server`: "All code in this package is experimental and under active development" ([README](https://github.com/google-gemini/gemini-cli/tree/main/packages/a2a-server)).
- The A2A site says a coding assistant with the A2A CLI and its Agent Skill can "discover, message, and delegate to any A2A agent", without naming one.

Carries (by design): task, messages, artifacts, a shared `contextId`. Loses: internal state. Fits the Handoff shape on paper; no Harness of the three exposes it.

## 7. Vendor plugin: `openai/codex-plugin-cc`

Official OpenAI Claude Code plugin ([repo](https://github.com/openai/codex-plugin-cc)). Uses the local `codex` binary and app server.

- `/codex:transfer`: "Creates a persistent Codex thread from the current Claude Code session" via Codex's external-agent session importer, then prints `codex resume <session-id>`. Source transcript must be under `~/.claude/projects`. Lossiness is the same as Codex import (section 3).
- `/codex:rescue`: hands a task to Codex through a `codex:codex-rescue` subagent; `--resume`/`--fresh`, `--model`, `--effort`, background jobs.
- `/codex:review`, `/codex:adversarial-review`: read-only Codex review of uncommitted changes or a branch diff.
- Review gate: a `Stop` hook runs a Codex review of Claude's response and blocks the stop on issues.
- `/codex:status`, `/codex:result`, `/codex:cancel`, `/codex:setup`.

No Codex → Claude Code direction is documented; results return as text inside Claude Code. No equivalent plugin for Antigravity found **[unverified]**.

## Unverified

- Claude Code plan-file location/format and any official transcript export.
- Antigravity MCP server mode; absence of A2A in Claude Code, Codex and Antigravity (absence of evidence only).
- Whether `codex mcp-server` was removed or only hidden (not present in 0.172.0 help or `main.rs`).
- Codex session on-disk format beyond the directory name.
