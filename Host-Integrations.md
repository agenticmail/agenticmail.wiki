# Host Integrations

> One AgenticMail dispatcher per LLM host. Currently shipping for Claude Code; planned for three more.

The `@agenticmail/claudecode` package is the reference implementation. The Codex CLI, Grok Build, and Hermes Agent integrations follow the same architecture, each adjusting only for the target host's plugin/hook conventions.

## What every integration needs

Every host package implements the same five primitives:

1. **MCP server registration** — write into the host's config so the MCP toolbelt becomes available to the model.
2. **Sub-agent registration** — surface every AgenticMail account as a host-native subagent the model can call directly.
3. **Lifecycle hooks** — `SessionStart` (capabilities blurb), `UserPromptSubmit` (mail context), `Stop` (autonomous-mode awareness).
4. **Headless dispatcher** — long-running daemon that wakes one fresh model turn per new-mail / new-task event.
5. **Installer + uninstaller** — `agenticmail-<host>-install` / `-uninstall` that patches/cleans up the host's config files idempotently.

If a host doesn't support one of these as a first-class primitive, the package documents the workaround.

## Status matrix

| Host | Package | MCP | Subagents | Hooks | Headless | Status |
|---|---|---|---|---|---|---|
| Claude Code (Anthropic) | [`@agenticmail/claudecode`](https://github.com/agenticmail/agenticmail/tree/main/packages/claudecode) | ✅ native | ✅ native | ✅ native | ✅ SDK | **Shipping** (0.2.8) |
| Codex CLI (OpenAI) | `@agenticmail/codex` (planned) | ✅ native (TOML) | ✅ `spawn_agent` | ✅ native (8 events, **byte-compat with Claude Code**) | ✅ `@openai/codex-sdk` | [Researched](Integration-Codex) |
| Grok Build (xAI) | `@agenticmail/grok-build` (planned) | ✅ announced | ✅ native | ✅ native (17 events) | ✅ ACP / `-p` | [Researched](Integration-Grok-Build) |
| Hermes Agent (Nous Research) | `@agenticmail/hermes` (planned) | ✅ native | ✅ `delegate_task` | ✅ native (richer than CC) | ✅ Python SDK | [Researched](Integration-Hermes) |

## Architectural overlap

Across all four hosts, roughly 70% of the dispatcher code is identical: SSE channel management, per-agent serialization, wake-coalesce, wake-budget, catch-up scan, state persistence, activity reporting. The host-specific bits are:

- **Spawning a model turn.** Claude Code uses `@anthropic-ai/claude-agent-sdk`'s `query()`. Codex CLI's headless mode is TBD (likely `codex -p`). Grok Build uses ACP-over-stdio or `grok -p`. Hermes Agent uses `from run_agent import AIAgent`.
- **Config-file layout.** Each host stores its settings + hooks + MCP servers in a different path/shape.
- **Subagent definition format.** Claude Code: markdown with YAML frontmatter in `~/.claude/agents/`. Grok: JSON entries in `subAgents[]`. Hermes: plugin entry-points. Codex: TBD.

To keep the four packages DRY, the plan is to factor out **`@agenticmail/host-toolkit`** — a shared library with:

- `Dispatcher` base class (everything except the `spawnWorker` and `installer` slots).
- `DispatcherState` (persistence, already isolated).
- `runCatchUp` (mail + task backlog).
- `composeWakePrompt` (thread cache + agent memory injection).
- `WakeBudget`, `WakeCoalesce` (rate limiter + debounce).
- The capabilities-blurb generator.

Each host package then becomes a thin layer (~500 lines) that supplies host-specific `spawnWorker`, `Installer`, and event-name mappings.

## Read next

- [Integration: Codex CLI](Integration-Codex) — OpenAI's Codex agent, deliberate Claude Code clone of hook surface
- [Integration: Grok Build](Integration-Grok-Build) — xAI's freshly-released agent CLI
- [Integration: Hermes Agent](Integration-Hermes) — Nous Research's Python-native agent runtime
