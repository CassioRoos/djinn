# guided-execution-steering — questions

Upsert-only: append with the next free ID; update only by adding answers,
status changes, History lines; supersede, never delete. Questions that change
a contract get **promoted** immediately and marked so here.

Statuses: `open` · `answered` · `promoted` (lives in a permanent home now —
link it) · `parked` (MUST name its wake-up trigger) · `superseded`.

<!-- Record skeleton:

### Q-001 — <one-line question>
- **Status:** open · **Priority:** P0/P1/P2 · **Opened:** YYYY-MM-DD
- **Origin:** <what raised it, with evidence ref>
- **Question:** <the precise decision needed>
- **Answer:** <when it exists, with evidence grade — MEASURED/CONFIRMED/REPORTED>
- **History (YYYY-MM-DD):** <appended>
-->

### Q-001 — Which scopes may define or override execution policy?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-001 and D-004 require deterministic inheritance.
- **Question:** Is v1 resolution `task > proposal/build > project > system`, or
  must epic and per-proposal-target overrides also exist?
- **Answer:** —
- **History (2026-07-29):** Current recommendation is
  `task snapshot > proposal/build override > project default > system default`;
  defer epic and per-target overrides until a demonstrated use case.

### Q-002 — Which input intents ship in the first guided release?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** External prior art and D-002 distinguish different meanings of
  user input while work is active.
- **Question:** Does v1 expose only boundary-aware steer, or all three explicit
  intents: steer current run, queue future work, and interrupt?
- **Answer:** —
- **History (2026-07-29):** Competitive review recommends all three semantics,
  even if the first UI is small: safe-boundary steer, FIFO enqueue, and stop/
  interrupt. Late steering requires enqueue as a correctness fallback.
- **History (2026-07-29):** The cockpit vertical-slice spec narrows the first UI
  to Steer + existing Stop. Enqueue remains a durable state/correctness fallback
  but should not become automatic delivery to a replacement worker.

### Q-003 — What is the minimal cross-artifact verification schema?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-003 requires guided tasks to be user-checkable.
- **Question:** Which fields are common to HTTP requests, UI previews, commands,
  queries, infrastructure plans, examples, and migrations, and which belong in
  typed adapters?
- **Answer:** —
- **History (2026-07-29):** D-006 proposes a typed milestone envelope plus
  incremental artifact adapters instead of a full cross-product schema.

### Q-004 — How do policy changes behave during an active task?
- **Status:** open · **Priority:** P1 · **Opened:** 2026-07-29
- **Origin:** D-004 snapshots effective policy while the owner wants
  configurability.
- **Question:** Can autonomous become guided immediately? What confirmation or
  draining is required when guided becomes autonomous with pending steering or
  an approval checkpoint?
- **Answer:** —

### Q-005 — Who may steer, inspect, and approve a task?
- **Status:** open · **Priority:** P1 · **Opened:** 2026-07-29
- **Origin:** Steering is a mutation-capable control plane, not merely chat.
- **Question:** Are permissions limited to task creator/build owner/admin, or do
  proposal participants and project members receive distinct steer/check/approve
  capabilities?
- **Answer:** —

### Q-006 — What guided-build concurrency and wave policy ships first?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-007 and E-014 show that live interaction is ineffective when
  dispatch outruns human inspection.
- **Question:** Does v1 default guided builds to one active implementation task,
  and which validation policies may hold the next dependency wave?
- **Answer:** —

### Q-007 — What identity and race contract targets active steering?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-002 and competitor protocols target an expected active turn and
  demote late steering to queued input.
- **Question:** Must a steer name task, attempt, session, role, and expected turn;
  what state machine and idempotency key prove it was applied exactly once?
- **Answer:** —
- **History (2026-07-29):** The cockpit spec recommends a client-observed
  expected session plus server-resolved run/attempt/session/turn. Replacement
  mismatch queues the direction for explicit re-targeting; it is never silently
  injected into a new attempt.

### Q-008 — What classifier confidence requires explicit scope confirmation?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-009 adopts hybrid routing after the open-source review.
- **Question:** Which messages may be automatically treated as local context or
  future work, and which signals force confirmation before proposal/task
  contract mutation?
- **Answer:** —

### Q-009 — Which worker-session capabilities are mandatory for v1 adapters?
- **Status:** open · **Priority:** P0 · **Opened:** 2026-07-29
- **Origin:** D-010 and E-021 show broad ACP adoption with uneven maturity.
- **Question:** Are prompt streaming, stable session identity, safe cancel,
  approval requests, tool events, resume, mode changes, and next-turn steering
  all mandatory, and what fallback is permitted for each missing capability?
- **Answer:** —
