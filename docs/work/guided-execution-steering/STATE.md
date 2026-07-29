# guided-execution-steering — toolshed state

Convention: [../TOOLSHED.md](../TOOLSHED.md) (read it once; it is short).
**Read this file first in every session, any model.** Then work the records:
[decisions.md](./decisions.md) · [questions.md](./questions.md) ·
[evidence.md](./evidence.md) · [discussion.md](./discussion.md) ·
[competitive-review.md](./competitive-review.md) ·
[open-source-review.md](./open-source-review.md) ·
[open-source-deep-dive.md](./open-source-deep-dive.md) ·
[competitor-difference-leverage-map.md](./competitor-difference-leverage-map.md) · [guided-execution-cockpit-spec.md](./guided-execution-cockpit-spec.md) · [assumptions-review.md](./assumptions-review.md) ·
[market-positioning.md](./market-positioning.md) · [competitor-findings-index.md](./competitor-findings-index.md).

Skill: **toolshed** (`/toolshed`). Path under **docs/**: `docs/work/guided-execution-steering/`.

**Shape law:** resume surface (soft cap ~120 lines for new toolsheds). No full
closeout packet, no evidence appendix, no W-registry dump here. Ledgers in
D/Q/E; optional ship matrix → `packet.md`. Evidence may also live in **PR/CI**.
Gates: `assert-started.sh` / `assert-state.sh` (`--soft` for legacy bloat).

- **Goal:** Define autonomous/guided execution with safe steering and checkable tasks · **Ticket:** _none_
- **Opened:** 2026-07-29 · **Repo:** djinn · **Convention:** v2.1
- **Status:** architecture and market shaped; security, native slice, and owner decisions await validation

## Understanding (evidence before proposal — the gate)

### What exists

- **Verified:** Proposals are already collaborative living specs with revisions,
  sign-off invalidation, freeze/abort, and build reconciliation
  (`README.md:24,54-70`; `server/crates/djinn-core/src/models/proposal.rs:42-87`;
  `server/crates/djinn-coordinator/src/rules.rs:392-427`).
- **Verified:** Task execution is not interactive. `TaskSessionPage` renders a
  transcript without a composer, and `SessionThread` drops user messages
  (`ui/src/pages/TaskSessionPage.tsx:298-310`;
  `ui/src/components/SessionThread.tsx:228-251`).
- **Verified:** The reply loop has a safe steering seam between durable
  assistant/tool-result persistence and the next provider request
  (`server/crates/djinn-slot/src/reply_loop/turn.rs:779-900,1389-1412,1735-1741`).
- **Verified:** Session messages are durable and reconstructable across
  compaction boundaries
  (`server/crates/djinn-db/src/repositories/session_message.rs:228-242,329-367`).
- **Verified:** A human can add a task comment, but ordinary `user` comments are
  excluded from worker feedback selection
  (`server/crates/djinn-control-plane/src/tools/task_tools/mod.rs:720-755`;
  `server/crates/djinn-slot/src/helpers/feedback.rs:5-25`).
- **Verified:** Project configuration exists, while the current task execution
  context is a single-purpose tagged enum rather than a composable workflow
  policy (`server/crates/djinn-db/src/repositories/project.rs:9-26`;
  `server/crates/djinn-core/src/models/task.rs:455-465,539-584`).

### Requirements learned from the owner

- **Reported:** Preserve the existing autonomous "pile work and finish it"
  workflow.
- **Reported:** Add an optional guided workflow where people can watch progress
  and steer while execution continues.
- **Reported:** Every guided task must expose something a user can actually
  check. For API v0 work, this includes contract-backed dummy responses or an
  equivalent runnable preview.
- **Reported:** Guided execution changes task decomposition and how progress,
  evidence, next steps, and deliverables are presented.

### Assumptions and unknowns

- **Confident:** Steering should be delivered only at safe turn boundaries, not
  during a provider stream or tool mutation.
- **Confident:** Execution profile, per-message intent, and validation policy
  should be independent internally, with simple presets in the UI.
- **Untested:** Exact-once steering delivery across worker crashes and late
  completion races.
- **Untested:** The best configuration inheritance levels and mid-run mode
  transition rules.
- **Untested:** The minimum verification-contract schema that covers API, UI,
  CLI, data, infrastructure, library, and migration work without becoming a
  generic JSON junk drawer.

The owner reviewed the core findings and product direction in the
2026-07-28/29 discussion captured in `discussion.md`.

## Now / Next / Blocked

Keep short. Point at record IDs or PR checks; do not restate ledgers.

- **Now:** Cockpit, assumptions, competitor pool, and market position captured; D-005 through D-011 proposed.
- **Next:** Decide Q-002/Q-005/Q-006; implement Cockpit Slice 0 then native steer.
- **Blocked:** No implementation blocker; owner decisions are required before
  promoting these proposed contracts into a permanent spec/ADR.

## How to verify (keep runnable)

> Commands a fresh session can run blind (tests, curls, queries). PR/CI links OK.

```sh
sh /Users/croos/.codex/skills/toolshed/scripts/assert-started.sh guided-execution-steering
sh /Users/croos/.codex/skills/toolshed/scripts/assert-state.sh guided-execution-steering
rg -n "D-0(0[1-9]|1[01])|Q-00[1-9]|E-0(0[1-9]|1[0-9]|2[0-3])" \
  docs/work/guided-execution-steering
```

## Session log (append-only, one line per session)

- 2026-07-29 — seeded (toolshed v2.1).
- 2026-07-29 — oriented from current code, captured the owner discussion, and
  shaped configurable guided execution plus checkable-task contracts.
- 2026-07-29 — Godfly review compared current competitors, superseded the
  two-axis model, and added guided dispatch pacing and scope-routing contracts.
- 2026-07-29 — inspected 15 pinned open-source repositories, narrowed Djinn's
  differentiation, and replaced explicit-only scope routing with a hybrid gate.
- 2026-07-29 — deepened all 15 profiles, found Kilo Gas Town overlap and ACP
  convergence, and shaped a capability-negotiated worker-driver boundary.
- 2026-07-29 — separated the 15 products by durable unit, control locus, trust
  boundary, and extension surface, then derived a layered Djinn leverage stack.
- 2026-07-29 — mapped the live task path and shaped the Guided Execution
  Cockpit, including the SSE security prerequisite and native vertical slices.
- 2026-07-29 — positioned the combined product as a governed AI software
  delivery control plane and captured its buyer, wedge, threats, and proof bar.
- 2026-07-29 — indexed the decisive findings, threat, leverage, and Djinn
  advantage for all 15 repositories plus five commercial/adjacent products.
- 2026-07-29 — added Factory, Warp Oz, Kiro, and Jules; Factory/Oz materially
  narrow the defensible control-plane claim to governed intent and evidence.
