# Current Milestone — 0.9.x

The 0.9.x cycle (2026-05-14 → 2026-05-15) was a focused push that turned AgenticMail from "works for the happy path" into "operationally robust under multi-agent broadcast bursts, restart cycles, and real web-UI usage." Fifteen releases in roughly 24 hours, almost all driven by user reports against running production traffic.

This page is the human-readable ledger; the [CHANGELOG](https://github.com/agenticmail/agenticmail/blob/main/CHANGELOG.md) has the canonical entry per version.

## Theme by theme

### Multi-agent wake semantics

The first half of 0.9.x rebuilt how the dispatcher decides whose turn it is to take a Claude turn when a mail lands on a thread with multiple recipients.

| Version | Change |
|---|---|
| **0.9.0** | Wake default changed from "wake every CC'd recipient" to **To-only** + explicit `wake: [...]` opt-in. Adds `ThreadCache` (last K envelopes per thread, on disk) and `AgentMemoryStore` (per-(agent, thread) markdown the worker writes via `save_thread_memory`). |
| **0.9.1** | Visibility — dispatcher activity registry, `check_activity` MCP tool, per-recipient `wasOnTo` flag on SSE events. |
| **0.9.2** | `reply_email` rewritten: put original sender on To, others on Cc (was lumping everyone on To, defeating wake gating). |
| **0.9.4** | **Per-agent serialization.** At most ONE worker runs per agent at a time. Burst of 5 emails for the same agent serializes through a `Map<agentId, Promise>` chain. Global cap bumped 10 → 50. Plus `unhandledRejection` + `uncaughtException` guards in `dispatcher-bin.ts` that log + continue rather than terminating. |
| **0.9.5** | Dedup queued wakes against UIDs the worker already read mid-turn — a `read_email(uid)` from inside a running worker now drops any queued wake on that UID. |

### Dispatcher robustness + restart recovery

The dispatcher used to crash on bundling errors, lose all dedup state on restart, and silently drop any mail that arrived during downtime.

| Version | Change |
|---|---|
| **0.9.6** | Fixed crash-loop on startup: `Dynamic require of "events" is not supported`. Root cause: `dispatcher.ts` imported `@agenticmail/core` but core was missing from `package.json` dependencies, so tsup inlined it (along with nodemailer/imapflow/mailparser's CJS code) into the ESM bundle. Adding core to deps fixed it. |
| **0.9.7** | Fixed `TypeError: Cannot read properties of undefined (reading 'uid')` on lone leading-edge wakes — sentinel queue entry with `events: []` would hit `newMailPromptForBatch([])` after the debounce window if no follow-up events arrived. Added short-circuit. |
| **0.9.8** | **Restart recovery.** New `dispatcher-state.ts` persists `{ lastSeenUid, seenUids[] }` per account at `~/.agenticmail/dispatcher-state.json` (debounced 2s, atomic `.tmp` + rename, capped at 256 UIDs/account). On restart: seenUids restore (IDLE replays stay deduped), and a one-shot catch-up scan via `/mail/inbox` + `/tasks/pending` synthesizes SSE events for unprocessed UIDs/tasks. First-run safety: empty cursor seeds at max UID instead of replaying the whole inbox. |

### Web UI performance + UX

The web UI was unusably slow and had several broken interactions. Most got fixed in a 24-hour stretch driven by direct user reports.

| Version | Change |
|---|---|
| **0.9.8** | `/mail/digest` rewritten: ~2.4s → ~150ms. Was fetching the FULL RFC822 source of every UID just to slice the first 240 chars of body; now does one mailbox lock with `SEARCH ALL` (authoritative total) + truncated source fetch (8 KB max) + `Promise.all` over `mailparser`. Pagination's `total` switched from stale `mailboxInfo.exists` to the SEARCH-derived count, fixing "Next button stuck disabled on every folder >50 messages." |
| **0.9.9** | **SSE multiplex.** `sse.js` was opening one SSE connection PER agent. With 5 agents + the `/system/events` activity-badge stream = 6 connections, exactly the browser cap. Every other request hung waiting for a slot. Refactor: one shared `/system/events` SSE for the whole UI; per-agent new-mail events fan out via `pushSystemEvent({type:'new_mail', agentId, ...})`. 6 → 1 connections. Also: parsed-message LRU (60s TTL, 200 entries) for `/mail/messages/:uid`, stripped raw attachment binaries from the response, added `Cache-Control` headers on static assets, and FIXED all 78 TypeScript errors in the api package (root cause: `@types/express@^5` with `express@^4` runtime). |
| **0.9.10** | Back button from message detail no longer leaves the message view stuck on screen. The 0.9.8 `route()` rewrite short-circuited on `selectedFolder` equality, but the folder doesn't change when opening a message — so Back to the folder list early-returned and left message-detail DOM in place. Added a `currentView` tracker. |
| **0.9.11** | Activity badges paint immediately on page load instead of waiting for the next worker heartbeat (~30s). Added a one-shot `GET /dispatcher/activity` backfill on `subscribeToActivity()`. |
| **0.9.12** | Pager Prev button was rendered as a literally empty `<button>` — `data-icon="back"` was metadata only, nothing populated innerHTML. Only Next got the icon assigned. Fix: assign icon HTML to both. (Also in 0.9.12: SessionStart hook — see below.) |
| **0.9.13** | Wake allowlist silently excluded everyone when sent as a JSON string. `normalizeWakeList` had a CSV fallback that turned `wake: '["orion"]'` (Claude sometimes JSON-stringifies arrays) into `['["orion"]']` — a single-name list with brackets/quotes baked in. Fix: detect `[...]` shape, JSON.parse, fall back to CSV. Added 7 regression tests. |
| **0.9.14** | Moving an email to Spam/Archive: mail disappeared from inbox but never landed in target. Two bugs: (a) API destructured `{from, to}` but UI sent `{folder, toFolder}` → 400 silently → mail never moved; (b) folder cache went stale after first-time folder creation, so Archive tab showed "No Archive folder" even after one had just been created. Fixed both. |

### Capabilities preamble for Claude Code

| Version | Change |
|---|---|
| **0.9.12** | Registered the mail-hook on `SessionStart` in addition to `UserPromptSubmit` + `Stop`. SessionStart fires on `startup` / `resume` / `compact` — critically including post-auto-compaction, where `session_id` stays the same so naive per-session-id dedup would silently swallow the re-inject. Carries a ~250-token capabilities blurb explaining when to reach for AgenticMail (multi-role parallel work, durable async coordination, sub-tasks that need to talk to each other) and the three high-leverage tools (`create_account`, `send_email` with `wake`, `call_agent`/`wait_for_email`). |

## Where things stand

- **Dispatcher:** survives restarts, replays missed mail/tasks on reconnect, dedupes IMAP IDLE replays, never crashes on a single bad event. Per-agent serialization prevents burst-driven crashes.
- **Web UI:** loads in ~200 ms instead of ~3 s, back button works, pagination works on >50-message folders, move-to-spam/archive works, badges paint on connect, refresh doesn't hang.
- **MCP toolbelt:** 60+ tools, with the capabilities blurb landing on every fresh Claude Code session (including post-compact) so the model knows when to reach for AgenticMail.
- **Test coverage:** 495 tests pass across core/api/claudecode/mcp.

## Tests

| Package | Test count |
|---|---|
| `@agenticmail/core` | 362 |
| `@agenticmail/claudecode` | 121 |
| `@agenticmail/api` | 19 |
| **Total** | **502** |

## Open follow-ups (carry into next milestone)

- The dispatcher's auto-compact-aware capabilities blurb is Claude-Code-only. Same idea needs to extend to whatever new hosts we ship.
- The IMAP receiver pool uses one connection per agent; a flood of message-detail clicks can serialize on the mailbox lock. Add a small connection pool.
- The wake-budget circuit breaker is in-memory (resets on restart). Move it into the persisted `dispatcher-state.json` so a malicious or runaway thread can't "reset" by crashing the dispatcher.
- `pending_outbound` flow has pre-existing TS errors disabled with strict mode at the per-route level — clean up to keep the strict-mode signal honest.
