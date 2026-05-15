# Integration: Codex CLI (OpenAI)

> **Status:** Research in progress. This page will be filled in when the research agent finishes. Preliminary signal below.

## Preliminary signal

While the full research is still being compiled, the agent has already confirmed that Codex CLI's source ([github.com/openai/codex](https://github.com/openai/codex)) ships a hook system in `codex-rs/hooks/src/lib.rs` with this event surface:

```rust
pub const HOOK_EVENT_NAMES: [&str; 8] = [
    "PreToolUse",
    "PermissionRequest",
    "PostToolUse",
    "PreCompact",
    "PostCompact",
    "SessionStart",
    "UserPromptSubmit",
    "Stop",
];
```

This is a **strict superset of Claude Code's hook surface** (Claude Code has `SessionStart`, `UserPromptSubmit`, `Stop`, `PreToolUse`, `PostToolUse`, `PreCompact`, `PostCompact`). Codex adds one extra event (`PermissionRequest`) but the seven shared events use the same names AND the same I/O contract (JSON stdin / JSON stdout).

This is a striking finding: Codex CLI appears to deliberately mirror Claude Code's hook ABI, which means our existing `mail-hook.ts` from `@agenticmail/claudecode` can port to Codex with **only path changes** — no schema rewrite.

## Pending confirmation

The full research is checking:

- **MCP support** — config path (`~/.codex/...`?), shape (object map vs array), install command (`codex mcp add`?).
- **Sub-agent registration** — does Codex have a Task/Agent primitive? If so, where are subagent definitions kept?
- **Headless mode** — is there a `codex -p "..."` flag, a JS/Python SDK, or only the interactive REPL?
- **Install pattern** — npm-global? Standalone binary? Where is the user config file?

Once the research is done, this page will get the full report and the package design.

## Tentative shape

Based on the hook-name evidence alone, expect:

- `@agenticmail/codex` as an npm-installable package (parity with `@agenticmail/claudecode`).
- Installer patches `~/.codex/<settings>.json` (or wherever Codex keeps it) to register the MCP server + hooks + subagent definitions.
- `mail-hook.ts` ports from claudecode unchanged except for the resolved config path and the hook command path.
- Dispatcher daemon ships a `--harness=codex` mode that spawns Codex turns via whatever headless API Codex exposes.
- ~85% code reuse from the claudecode package — highest reuse of the three planned integrations.

This page will be rewritten with the canonical plan once the research agent returns.
