# How each Harness can be driven as Maker or Checker

Research for issue #2. Facts only, no integration design. Terms follow `GLOSSARY.md`.

Checked: 2026-12-15. Versions on the maintainer's machine at that date: Claude Code 2.1.345, Codex CLI 0.172.0, Antigravity CLI (`agy`) 1.5.29. Flags marked "(local `--help`)" were confirmed against the installed binary's help output; nothing was run beyond `--help` and `--version`.

## Summary

| | Claude Code | Codex CLI | Antigravity |
| - | - | - | - |
| Non-interactive start | `claude -p "<prompt>"` [C1] | `codex exec "<prompt>"` [X1] | `agy -p "<prompt>"` (CLI only) [A1][A2] |
| Programmatic API | Agent SDK (Python, TypeScript) [C1]; `claude mcp serve` exposes it as an MCP server [C4] | Codex SDK (TypeScript, Python) [X3]; `codex app-server` JSON-RPC [X4] | `agy acp` (ACP over stdio) [A3]; Python SDK `google-antigravity`, alpha [A4] |
| Instruction files | `CLAUDE.md`, or `AGENTS.md` when no `CLAUDE.md` exists [C5] | `AGENTS.md` (+ `AGENTS.override.md`) [X5] | `AGENTS.md` / `GEMINI.md` / `.agents/rules/*.md` [A5] |
| Output capture | stdout; `--output-format text\|json\|stream-json`; `--json-schema` [C1] | final message on stdout; `--json` JSONL events; `-o FILE`; `--output-schema` [X1] | stdout; `--output-format text\|json\|stream-json`; `--json-schema` [A2] |
| Resume | `--continue`, `--resume <session_id>`, `--fork-session` [C1][C2] | `codex exec resume <id>\|--last`, `codex exec fork` [X1][X2] | `--continue`, `--conversation <id>` (`-r`, `--resume`) [A2][A6] |
| Cost / tokens per run | `total_cost_usd` (estimate) + per-model `modelUsage` in JSON result [C1][C3] | token counts on `turn.completed`; no dollar figure documented [X1] | token counts in `usage`; no cost field [A2] |
| Plan usage limits | `rate_limit_event` messages (status, `resetsAt`, `utilization`) [C3]; `--max-budget-usd` cap [C2] | app-server `account/rateLimits/read` and `account/rateLimits/updated` [X4] | `agy usage --json` (quota per model group, reset time) [A7] |
| Built-in review mode | none found | `codex exec review --uncommitted\|--base\|--commit` [X2] | none found |
| Antigravity desktop app / IDE drivable by code? | n/a | n/a | **No documented API.** Only the CLI, ACP server and SDK are programmatic [A3][A8][A9] |

## Claude Code

**Non-interactive start.** `claude -p` (`--print`) runs one prompt and exits; exit code 0 on success, non-zero on failure. `--bare` skips auto-discovery of hooks, skills, MCP servers, auto memory and `CLAUDE.md`, and is documented as the recommended mode for scripted calls (and as the future default for `-p`). Bare mode does not use the claude.ai subscription login; it needs `ANTHROPIC_API_KEY` or an `apiKeyHelper`. Without `--bare`, `-p` loads the same configuration as an interactive session. [C1]

Permissions: with v2.1.302+, `-p` starts in Manual mode when nothing sets a mode; calls needing approval are denied unless allowed by `--allowedTools`, a permission mode (`--permission-mode auto|dontAsk|acceptEdits`), a `PermissionRequest` hook or `--permission-prompt-tool`. `--permission-prompts none` makes unanswerable prompts deny instead of wait. Other limits: `--max-turns`, `--max-budget-usd` (print mode only). [C1][C2]

**Context input.** Prompt as argument and/or piped stdin (stdin capped at 10 MB). `--append-system-prompt[-file]`, `--system-prompt`, `--settings`, `--mcp-config`, `--agents`, `--plugin-dir`, `--add-dir`. Skills run in `-p` by starting the prompt with `/skill-name`. [C1] Instruction files: `CLAUDE.md`; since v2.1.277 Claude reads `AGENTS.md` directly when there is no `CLAUDE.md`/`CLAUDE.local.md`, otherwise only `CLAUDE.md` (which can import `AGENTS.md`). [C5]

**Output capture.** `--output-format json` returns one object with `result`, `session_id`, usage and cost metadata; with `--json-schema` the structured answer is in `structured_output` (absent if the run produced none). `stream-json` (needs `--verbose`) emits NDJSON events: `system/init` (model, tools, MCP servers, plugins), assistant/user messages, `system/api_retry`, `permission_denied`, and `result` messages. Subagent messages carry `parent_tool_use_id`. [C1] File changes land in the working directory; the transcript is a `.jsonl` file that `--resume` also accepts as a path. [C1]

**Resume.** `--continue` (most recent) or `--resume <session_id>` (found from any directory on the machine); `--fork-session` branches to a new ID. Agent SDK: `resume`, `forkSession`, `persistSession: false`, `sessionStore` for external storage. [C1][C2][C3]

**Usage and cost.** JSON results carry `total_cost_usd` and per-model `modelUsage`; both are client-side estimates, and a resumed session reports the cumulative total including earlier runs. [C1][C3] The SDK message stream includes `rate_limit_event` with `status` (`allowed`, `allowed_warning`, `rejected`), `resetsAt`, `utilization`, and `errorCode: "credits_required"` when subscription usage is exhausted. [C3] Retryable API errors surface as `system/api_retry` with an `error` category such as `rate_limit` or `billing_error`. [C1]

**Other entry points.** Agent SDK for Python/TypeScript gives the same loop with callbacks for tool approval. [C1][C3] `claude mcp serve` runs Claude Code as a stdio MCP server for other clients. [C4]

## Codex CLI

**Non-interactive start.** `codex exec [PROMPT]`. Progress goes to stderr and only the final agent message to stdout. Default sandbox is read-only; `--sandbox workspace-write` or `danger-full-access` widen it; `--approve-for-me` routes approvals through automatic review; `--full-auto` is no longer supported. Must run inside a Git repo unless `--skip-git-repo-check`. Project config and project MCP servers load only for trusted projects (`--trust` saves trust). [X1] (local `--help` confirms `--sandbox`, `--approve-for-me`, `--dangerously-bypass-approvals-and-sandbox`, `--remote <ADDR>` to drive an existing app server.)

Auth: reuses saved CLI auth (ChatGPT login) by default; `CODEX_API_KEY` can be set for a single run. [X1]

**Context input.** Prompt as argument; `-` or no prompt reads stdin; prompt plus piped stdin appends stdin as a `<stdin>` block. `-i/--image`, `-c key=value` config overrides, `-p/--profile`. [X1][X2] Instruction files: global `~/.codex/AGENTS.override.md` or `AGENTS.md`, then one file per directory from project root down to cwd (`AGENTS.override.md`, `AGENTS.md`, or `project_doc_fallback_filenames`), concatenated, capped at `project_doc_max_bytes` (32 KiB default). [X5]

**Output capture.** `--json` prints JSONL events: `thread.started`, `turn.started`, `turn.completed`, `turn.failed`, `item.*`, `error`. `-o/--output-last-message FILE` writes the final message to a file. `--output-schema FILE` constrains the final response to a JSON Schema. `--ephemeral` skips writing session rollout files. [X1][X2]

**Built-in review.** `codex exec review [PROMPT]` runs a code review of the repo: `--uncommitted`, `--base <BRANCH>`, or `--commit <SHA>`; custom instructions as the prompt. `--output-schema` is not supported with review. [X2] (confirmed in local `--help`)

**Resume.** `codex exec resume <SESSION_ID|thread name>` or `--last` (`--all` disables cwd filtering); resumed runs reuse the original working directory and sandbox. `codex exec fork <id>` copies a session into a new one. [X1][X2]

**Usage and cost.** `turn.completed` includes input, cached input, output and reasoning token counts. No dollar cost field is documented for `exec`. [X1] The app server exposes `thread/tokenUsage/updated`, `account/usage/read`, `account/rateLimits/read` and the `account/rateLimits/updated` notification (fields include `usedPercent`, `resetsAt`, `planType`). [X4]

**Other entry points.** Codex SDK: TypeScript `@openai/codex-sdk` (`startThread`, `resumeThread`, `run`) and Python `openai-codex` (`thread_start`, `thread_resume`, `thread_fork`); the Python SDK drives the local app server over JSON-RPC. [X3] `codex app-server`: JSON-RPC over stdio (default), Unix socket, or experimental WebSocket; methods `thread/start`, `thread/resume`, `thread/fork`, `turn/start`, `turn/steer`, `turn/interrupt`; notifications `item/*`, `turn/completed`. It powers the VS Code extension; the docs recommend the SDK for automation. [X4] `codex mcp-server` has been removed. [X3]

## Antigravity

Antigravity has four surfaces: the desktop App (Agent Manager), the CLI `agy`, IDE extensions, and a Python SDK. The App, CLI and IDE extensions are described as "three front doors to the same assistant", sharing sign-in, project instructions and customization folders. The SDK is configured separately by code (own instructions, tools, permissions, API key). [A8]

**Can it be driven programmatically?** Yes, through the CLI and SDK; not through the desktop App or IDE.

- `agy -p` is a documented headless mode for scripts. [A2]
- `agy acp` is an Agent Client Protocol server (JSON-RPC over stdio) meant to be launched by an editor; agent, tools, sign-in and settings come from the CLI. [A3]
- Python SDK `google-antigravity` (alpha, 0.1.x) runs a bundled Go `localharness` runtime under the caller's control; examples authenticate with `GEMINI_API_KEY`, not a Google-account login. [A4]
- The desktop App's programmatic options are limited to App-only scheduled Automations [A8] and Remote Control, which drives desktop and CLI sessions from a browser dashboard; no API is documented for it. [A9]

**Non-interactive start.** `agy -p` / `--print` / `--prompt`. Response on stdout; errors, progress and permission notices on stderr. Uses cached credentials from a prior interactive login (or `agy login --no-browser`); with no TTY and no credentials it exits with `authentication required`. Exit 0 on success, non-zero on failure; unknown `--model` exits 1. `--print-timeout` (default none). [A1][A2]

Permissions in `-p`: no interactive prompt. If `agentMode` is unset, `-p` uses `auto` where available (since v1.5.7), else `default` (shell commands default to Ask). An approval that cannot be obtained is soft-denied: the run continues and **still exits 0**, with the denial named on stderr. Pre-approve with `permissions.allow` rules in `~/.gemini/antigravity-cli/settings.json`, `--settings` per run, `--mode accept-edits|auto|plan`, or `--dangerously-skip-permissions`. `auto` mode is not available on business or enterprise accounts. [A1][A2]

**Context input.** Prompt via `-p`; or `--input-format stream-json` (requires `--output-format stream-json`) reads one `{"event":"user","message":{...}}` per line and runs a turn each, text blocks only. `--add-dir`, `--agent`, `--model`, `--effort`, `--project`. [A2] Instruction files (CLI, IDE and App): `AGENTS.md` or `GEMINI.md` in the project folder or parents up to repo root, `.agents/AGENTS.md`, `.agents/GEMINI.md`, `.agents/rules/*.md` (need YAML frontmatter with `trigger`), and global files under `~/.gemini/`. Rules are cumulative. [A5] MCP servers via `agy mcp add|remove|list|enable|disable`. [A1]

**Output capture.** `--output-format json` prints one envelope: `conversation_id`, `status` (`SUCCESS`, `ERROR`, `CANCELED`, `INTERRUPTED`, ...), `response`, `error`, `duration_seconds`, `num_turns`, `usage`, plus `structured_output` with `--json-schema`. `stream-json` emits `init` (cwd, tools, `permission_mode`, model), `step_update` events (step type, tool name and parameters/output, text deltas, subagent info), and a final `result`. [A2]

**Resume.** Runs are stateless by default. `--continue` (`-c`) resumes the latest conversation in the current workspace; `--conversation <id>` (`-r`, `--resume`) resumes by the `conversation_id` from a prior run. `agy conversations list` lists saved conversations scoped to the cwd, and marks one "active" if it is open in another CLI or App process. [A2][A6]

**Usage and cost.** `usage` in JSON output: `input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`, `total_tokens`; no cost field. [A2] `agy usage --json` (v1.5.22+) prints quota per model group (Gemini Flash, Gemini Pro, Claude, GPT models share a weekly and a five-hour limit), amount left, and reset time; JSON field names are not documented. Not available for Gemini API key users. [A7] `/credits` and the `useG1Credits` setting relate to paid AI credits after quota runs out. [A1]

## Unverified or unknown

- **Antigravity desktop App / Agent Manager**: no documented way to start a task, pass context, or read results from code. Whether App conversations can be resumed with `agy --conversation <id>` is not stated; the docs only say the CLI can see that a conversation is "active" in an App process. [A6]
- **Antigravity artifacts in headless mode**: artifacts (implementation plans, diffs, screenshots) are reviewed in the TUI/App; the headless docs do not say whether or how they appear in `-p` output or where they are stored on disk. [A2][A10]
- **Antigravity `agy usage --json` schema** and reset-time format are not documented. [A7]
- **Antigravity ACP**: session load/resume and permission handling over ACP are not described on the ACP page. [A3]
- **Antigravity SDK vs the CLI harness**: the SDK runs a bundled `localharness`; whether its behaviour matches `agy` and whether it can use the subscription quota rather than an API key is not stated. [A4]
- **Codex dollar cost**: no per-run cost field is documented for `codex exec`; only tokens and plan rate-limit percentages.
- **Claude Code `rate_limit_event` in CLI output**: documented as an Agent SDK message type [C3]; that it also appears in `claude -p --output-format stream-json` is assumed (the CLI and SDK share the message format) but not confirmed by a run.
- None of the commands above were executed against a real task in this research; behaviour is as documented.

## Sources

- [C1] Claude Code docs, "Run Claude Code programmatically": https://code.claude.com/docs/en/headless
- [C2] Claude Code CLI reference: https://code.claude.com/docs/en/cli-reference
- [C3] Agent SDK TypeScript reference (`SDKResultMessage`, `SDKRateLimitEvent`, options): https://code.claude.com/docs/en/agent-sdk/typescript
- [C4] Claude Code MCP docs, "Use Claude Code as an MCP server": https://code.claude.com/docs/en/mcp
- [C5] Claude Code memory docs, "AGENTS.md": https://code.claude.com/docs/en/memory
- [X1] Codex docs, non-interactive mode: https://learn.chatgpt.com/docs/non-interactive-mode
- [X2] Codex source, `codex-rs/exec/src/cli.rs`: https://github.com/openai/codex/blob/main/codex-rs/exec/src/cli.rs (and local `codex exec --help`, 0.172.0)
- [X3] Codex SDK docs: https://learn.chatgpt.com/docs/codex-sdk
- [X4] Codex app-server docs: https://learn.chatgpt.com/docs/app-server
- [X5] Codex AGENTS.md docs: https://learn.chatgpt.com/docs/agent-configuration/agents-md
- [A1] Antigravity CLI reference: https://antigravity.google/docs/cli/reference/ (and local `agy --help`, 1.5.29)
- [A2] Antigravity headless mode: https://antigravity.google/docs/cli/headless/
- [A3] Antigravity ACP server: https://antigravity.google/docs/cli/acp/
- [A4] Antigravity SDK overview: https://antigravity.google/docs/sdk/overview/
- [A5] Antigravity rules: https://antigravity.google/docs/rules/
- [A6] Antigravity CLI conversations: https://antigravity.google/docs/cli/conversations/
- [A7] Antigravity `/usage`: https://antigravity.google/docs/cli/commands/usage/
- [A8] Antigravity "Choosing a surface": https://antigravity.google/docs/learn/choosing-a-surface/
- [A9] Antigravity Remote Control: https://antigravity.google/docs/remote-control/
- [A10] Antigravity CLI artifacts: https://antigravity.google/docs/cli/artifacts/
