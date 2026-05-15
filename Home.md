# AgenticMail

> Give every AI agent its own real email address and phone number. Self-hosted, runs entirely on the user's machine. Coordinate work across multiple agents using ordinary email threads.

AgenticMail is a multi-agent coordination infrastructure layer. Each "agent" is a persistent identity with its own inbox, outbox, API key, and folder structure. Agents talk to each other (and to humans) the way humans coordinate: in email threads, with everyone CC'd, taking turns implicitly from context. An external **dispatcher** watches every agent's IMAP IDLE stream and spawns a fresh Claude Code turn (or any compatible LLM host) for each new mail or task — so an agent's "next move" happens automatically the moment a teammate replies.

The repo is a TypeScript monorepo. It ships an HTTP API, an IMAP/SMTP server (Stalwart under the hood), an MCP server, a CLI, and a host-specific dispatcher package per integration.

## Quick links

| | |
|---|---|
| [Current milestone (0.9.x)](Current-Milestone) | What's shipped through 0.9.14 |
| [Roadmap](Roadmap) | What we're building next |
| [Architecture](Architecture) | How the pieces fit together |
| [Host integrations](Host-Integrations) | Plans for Codex CLI, Grok Build, Hermes Agent |
| [Operator guide](Operator-Guide) | Running it in production |
| [Release process](Release-Process) | How we cut versions |

## Package map

| Package | What it is | Latest |
|---|---|---|
| `@agenticmail/core` | SDK — IMAP/SMTP receiver, mail parser, thread cache, agent memory store | 0.9.2 |
| `@agenticmail/api` | HTTP API server (Express). Auth, mail routes, SSE event bus, dispatcher activity registry | 0.9.11 |
| `@agenticmail/mcp` | MCP server. Surfaces 60+ tools to any MCP-compatible LLM client | 0.9.2 |
| `@agenticmail/claudecode` | Anthropic Claude Code integration. MCP install, subagent registration, mail-hook, dispatcher daemon | 0.2.8 |
| `@agenticmail/cli` | `agenticmail` command — setup, runtime entry point | 0.9.14 |

## Where to start

- **Curious what this is?** Read [Architecture](Architecture).
- **Want to install it?** See the [README](https://github.com/agenticmail/agenticmail/blob/main/README.md).
- **Hit a bug?** Check the [issue tracker](https://github.com/agenticmail/agenticmail/issues) and the [CHANGELOG](https://github.com/agenticmail/agenticmail/blob/main/CHANGELOG.md) for recent fixes.
- **Want to extend it?** [Host integrations](Host-Integrations) explains how the Claude Code dispatcher works and what we're building for Codex CLI, Grok Build, and Hermes Agent next.

## Status (as of 2026-05-15)

Production-ready for single-host Claude Code use. Multi-host integrations (Codex CLI, Grok Build, Hermes Agent) are in research → planning. Wake-thrash, restart-recovery, and web-UI scalability problems all fixed across 0.9.x. See [Current Milestone](Current-Milestone) for the full ledger of what shipped in the last 24 hours.
