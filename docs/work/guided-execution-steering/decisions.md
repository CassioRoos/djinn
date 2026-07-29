# guided-execution-steering — decisions (proto-ADRs)

Upsert-only. Contract-changing decisions promote to their permanent home the
moment they are decided (boundary rule — see [../TOOLSHED.md](../TOOLSHED.md)),
**in the same PR as the change they govern**. At close, `decided` records
transform into ADRs; keep them ADR-shaped as you write them and close-out is
mechanical.

**Scope bar:** record a decision when it is hard to reverse, spans components,
or affects security/operability. Trivial choices don't get records — archive
sprawl kills the practice as surely as missing records do.

**No advocacy documents:** every record needs ≥2 real options and at least one
honest downside of the chosen one. A decision with zero admitted negatives is
a sales pitch, and engineers learn to distrust the whole ledger.

<!-- Record skeleton — copy, increment, fill:

### D-001 — <one-line decision>
- **Status:** proposed · **Date:** YYYY-MM-DD
- **Context:** <the forcing situation, in two sentences>
- **Options:**
  1. <option> — for: … / against: …
  2. <option> — for: … / against: …
- **Encouraged option:** <n> — wins on <dimensions>. **Flip condition:** <what
  evidence/event would reverse this>.
- **Consequences:** <what this commits us to>
- **Evidence:** E-00x, E-00y, and/or PR/CI links
- **Commits:** <hash(es) once implemented>
- **History (YYYY-MM-DD):** <status changes, corrections — appended, loud>
-->

### D-001 — Model workflow as independent interaction and checkpoint policies
- **Status:** superseded by D-005 · **Date:** 2026-07-29
- **Context:** Djinn must preserve its autonomous working-machine behavior while
  adding an optional guided experience. Guided visibility must not imply that
  every checkpoint blocks on a person.
- **Options:**
  1. One enum of named modes (`autonomous`, `guided`, `guided_gated`) — for:
     simple UI and persistence / against: combinations multiply as behavior
     grows and product labels become runtime semantics.
  2. Independent typed axes for interaction (`autonomous` or `guided`) and
     checkpoints (`final_only`, `publish`, or `approval_required`) with named UI
     presets — for: composable, explicit behavior / against: more validation
     and resolution logic.
- **Encouraged option:** 2 — it preserves simple presets without creating mode
  explosion. **Flip condition:** Product evidence shows only two immutable
  workflows will ever exist and no mixed checkpoint behavior is useful.
- **Consequences:** Runtime policy must be typed and validated. UI presets map
  onto the underlying axes rather than becoming the storage contract.
- **Evidence:** E-006, E-007, E-008
- **Commits:** —
- **History (2026-07-29):** Competitive review showed that execution autonomy,
  per-message delivery intent, and validation/approval cadence are three
  independent contracts, not two. Superseded by D-005.

### D-002 — Deliver live steering only at safe reply-loop boundaries
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** A human must be able to redirect an active task without corrupting
  an in-flight command, tool result, or provider transcript.
- **Options:**
  1. Interrupt the current provider/tool operation and inject immediately — for:
     lowest perceived latency / against: partial side effects, invalid
     tool-use/result ordering, and lost work.
  2. Persist steering, then claim and append it after the current assistant and
     tool results are durable but before the next provider call — for:
     deterministic transcript and safe side effects / against: steering waits
     for long-running commands.
  3. End the worker and start a new session for every steer — for: simple
     isolation / against: expensive, loses live flow, and depends on full
     pause/resume correctness.
- **Encouraged option:** 2 — it matches the current reply-loop architecture and
  the intended "steer while sailing" experience. **Flip condition:** The runtime
  gains transactional cancellation of all tools plus provider-supported
  interruption with proven transcript integrity.
- **Consequences:** Steering needs a durable, idempotent delivery record, visible
  queue state, and a terminal guard so late messages cannot race task completion.
- **Evidence:** E-002, E-003, E-004, E-007
- **Commits:** —
- **History (2026-07-29):** Confirmed by Copilot and Cursor's boundary-aware
  steering. The implementation must also target an expected session/turn,
  expose delivery state, and fall back to queued delivery when a steer loses
  the completion race (E-009, E-010).

### D-003 — Require a typed user-checkable verification contract for guided tasks
- **Status:** superseded by D-006 · **Date:** 2026-07-29
- **Context:** Guided work is valuable only if the user can inspect meaningful
  progress. Generic acceptance criteria or invented sample output do not prove a
  deliverable is usable.
- **Options:**
  1. Reuse free-text acceptance criteria and let each worker explain how to
     check — for: no schema work / against: inconsistent UI, unverifiable claims,
     and no machine validation.
  2. Require one or more typed checkpoint specifications with runnable evidence
     appropriate to the artifact (HTTP request, preview URL, CLI command, query,
     plan, example, or migration fixture) — for: inspectable and renderable /
     against: planner complexity and artifact-specific adapters.
- **Encouraged option:** 2 — checkability becomes a real contract rather than a
  prompt convention. **Flip condition:** A spike shows a typed core cannot cover
  the main artifact classes without excessive custom fields; then retain a typed
  envelope with a validated custom adapter.
- **Consequences:** API dummy responses must be backed by an OpenAPI/schema or
  deterministic fixture. Guided task creation fails readiness when no usable
  checkpoint exists.
- **Evidence:** E-008
- **Commits:** —
- **History (2026-07-29):** The term `checkpoint` collides with Djinn's existing
  Git-resume checkpoint and competitors' undo snapshots. A full typed schema per
  artifact is also too large for v1. Superseded by D-006.

### D-004 — Resolve inherited policy into an auditable task snapshot
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Teams need project defaults and narrower overrides, but changing a
  default must not silently alter tasks already executing.
- **Options:**
  1. Resolve project/proposal settings dynamically on every turn — for:
     immediate global changes / against: nondeterministic behavior and weak audit.
  2. Resolve inheritance when a task is created or explicitly amended, persist
     the effective policy on the task, and record later policy changes as events
     — for: reproducibility and clear ownership / against: migration and
     propagation logic.
- **Encouraged option:** 2 — task behavior stays explainable. **Flip condition:**
  Operations requires an emergency global override; implement that as a narrow,
  explicit rollback gate rather than dynamic normal resolution.
- **Consequences:** The UI must show both effective policy and its source.
  Proposal/epic amendments need explicit propagation rules for not-yet-started
  tasks.
- **Evidence:** E-006, E-008
- **Commits:** —
- **History (2026-07-29):** Competitive review reinforced snapshotting: durable
  execution provenance is a stronger Djinn differentiator than mutable
  session-local settings (E-013).

### D-005 — Separate execution profile, message intent, and validation policy
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Competitors independently vary how autonomous a session is, what
  an input means while work is running, and whether evidence blocks progress.
  Treating those as one "mode" produces ambiguous runtime behavior.
- **Options:**
  1. One growing mode enum — for: a short settings form / against: hidden
     coupling, combinatorial names, and unsafe defaults.
  2. Three typed contracts with named presets: execution profile
     (`autonomous`, `guided`), per-message intent (`steer`, `enqueue`,
     `interrupt`), and validation policy (`final_only`, `publish_continue`,
     `approval_required`) — for: explicit semantics and composability / against:
     more resolution and UI work.
- **Encouraged option:** 2 — it matches proven product contracts while keeping
  simple presets. **Flip condition:** A usage study proves users cannot
  distinguish these intents even with contextual controls.
- **Consequences:** All authorized runs remain technically steerable and
  interruptible. `Autonomous` means no expected babysitting; `guided` changes
  decomposition, pacing, presentation, and validation cadence.
- **Evidence:** E-007, E-009, E-010, E-011
- **Commits:** —
- **History (2026-07-29):** Review of 15 open-source repositories strongly
  reinforced this separation. Plandex models autonomy, Goose/Continue/OpenCode
  model permissions, and Gemini/Codex model active input delivery independently
  (E-015, E-016).

### D-006 — Publish validation milestones through a typed envelope
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Guided tasks need inspectable proof, but `checkpoint` already
  means task-attempt resume state in Djinn and undo state in other tools.
  Requiring a unique schema for every artifact class would front-load a large
  adapter matrix.
- **Options:**
  1. Free-text verification — for: trivial implementation / against:
     inconsistent UI and unverifiable claims.
  2. Fully typed per-artifact contracts — for: maximum automation / against:
     large v1 schema and planner burden.
  3. A typed `validation_milestone` envelope with `kind`, `title`,
     `instructions`, `artifact_ref`, `expected`, and `gate`, backed by adapters
     for HTTP, preview URL, command, diff, test report, and custom evidence —
     for: stable rendering with incremental adapters / against: custom evidence
     remains less machine-checkable.
- **Encouraged option:** 3 — it makes proof durable without pretending all work
  has the same shape. **Flip condition:** The API spike demonstrates that
  adapter-specific fields are required for basic safety or rendering.
- **Consequences:** A guided task needs a usable milestone or an explicit
  `automated_evidence_only` justification. Dummy output must be contract-backed;
  a fake preview is not evidence.
- **Evidence:** E-008, E-011, E-014
- **Commits:** —
- **History (2026-07-29):** Spec Kit's independently testable user-story slices,
  Cline/Vibe's diff review, and gptme's isolated verifier reinforce durable
  evidence, while also showing that a generic checkpoint label is overloaded
  (E-017, E-018).

### D-007 — Pace guided dispatch around human inspection windows
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Djinn already dispatches multiple ready tasks within per-user,
  per-model, and per-lane limits. A transcript composer is useless for steering
  if the next dependency wave finishes before a person can inspect the current
  slice.
- **Options:**
  1. Keep existing dispatch and add chat — for: no scheduler changes / against:
     guided mode becomes observational theater.
  2. Give guided builds a small configurable active-task budget and optionally
     hold the next wave at validation milestones — for: meaningful steering
     windows / against: lower throughput and new scheduler state.
- **Encouraged option:** 2 — interaction must affect execution pace to be real.
  **Flip condition:** Controlled testing shows users can successfully steer
  normal-concurrency builds without stale feedback.
- **Consequences:** Default guided concurrency should be one for the first
  vertical slice, separately configurable from global model/lane capacity.
  Holding at a milestone is controlled by validation policy, not implied by all
  guided work.
- **Evidence:** E-012, E-014
- **Commits:** —
- **History (2026-07-29):** Cline Kanban and Vibe Kanban validate worktree-level
  parallelism plus explicit review surfaces. Their UX also demonstrates the
  stale-feedback risk when dependency chains auto-start aggressively (E-017).

### D-008 — Route maneuvers, follow-up work, and contract changes explicitly
- **Status:** superseded by D-009 · **Date:** 2026-07-29
- **Context:** A user message may correct the current maneuver, request future
  work, or change acceptance criteria. Silently injecting all three into the
  active worker would bypass Djinn's proposal governance.
- **Options:**
  1. Let the model infer every message's scope — for: minimal UI / against:
     silent scope drift and nondeterministic audit.
  2. Expose explicit routes: steer current worker, enqueue follow-up, or revise
     the proposal/task contract — for: governed changes and clear provenance /
     against: one extra user choice when intent is ambiguous.
- **Encouraged option:** 2 — it preserves the stable deliverable contract while
  allowing the sailing plan to change. **Flip condition:** A classifier reaches
  an agreed error threshold and always asks before contract mutation.
- **Consequences:** Steering cannot rewrite acceptance criteria. Contract
  changes enter proposal revision/reconciliation; follow-ups become queued work.
- **Evidence:** E-001, E-009, E-013
- **Commits:** —
- **History (2026-07-29):** Gemini CLI provides working prior art for classifying
  a steering hint as context or new work. Requiring three explicit controls for
  every message is unnecessarily heavy; D-009 replaces it with a hybrid gate.

### D-009 — Classify steering scope but gate contract mutations explicitly
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Most course corrections are obviously local context, and forcing
  users to classify every message adds friction. But an incorrect automatic
  classification must not silently rewrite signed acceptance criteria.
- **Options:**
  1. Three explicit input controls for maneuver, follow-up, and contract change
     — for: deterministic intent / against: noisy UX and unnecessary choices.
  2. Let the model classify and route every message — for: fluid interaction /
     against: silent scope drift and nondeterministic governance.
  3. Default input to safe-boundary steering, classify its scope, automatically
     enqueue clear follow-ups, and require confirmation before any proposal/task
     contract mutation — for: low-friction steering with a hard governance gate /
     against: classifier and confirmation state add implementation complexity.
- **Encouraged option:** 3 — it borrows Gemini's fluid steering without giving
  the classifier authority over the contract. **Flip condition:** Usability
  tests show classification errors are too frequent or confusing; fall back to
  explicit intent controls.
- **Consequences:** Every delivery records the classifier result and confidence.
  Contract-changing messages pause at a confirmation/reroute boundary; rejected
  classifications remain ordinary steering.
- **Evidence:** E-001, E-013, E-018
- **Commits:** —

### D-010 — Put agent runtimes behind capability-negotiated session drivers
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** Djinn currently owns its agent loop, while several relevant open
  repositories implement ACP and Codex exposes a separate app-server protocol.
  Rebuilding every CLI's session, streaming, approval, and cancellation
  behavior inside Djinn would create permanent adapter debt.
- **Options:**
  1. Keep only Djinn's native reply loop — for: one deterministic runtime /
     against: duplicates mature interaction runtimes and blocks agent choice.
  2. Replace the native loop with ACP — for: one external protocol / against:
     ACP capabilities vary by implementation and it does not own Djinn's work
     graph, queue semantics, or contract governance.
  3. Define an internal `WorkerSessionDriver` with capability negotiation; keep
     the native driver and add ACP plus Codex app-server adapters — for:
     incremental interoperability without surrendering the control plane /
     against: normalized lifecycle semantics and conformance tests are required.
- **Encouraged option:** 3 — Djinn remains the system of record while external
  agents become replaceable executors. **Flip condition:** A conformance spike
  shows ACP cannot safely expose required session identity, tool/approval
  events, cancellation, and resumability for the target agents.
- **Consequences:** Steering, enqueue, interrupt, approval, and event streaming
  are Djinn-level commands with driver capability flags. Unsupported operations
  fail visibly or use a declared fallback; no silent emulation.
- **Evidence:** E-021, E-022
- **Commits:** —

### D-011 — Exploit competitors through asymmetric integration layers
- **Status:** proposed · **Date:** 2026-07-29
- **Context:** The reviewed repositories expose different durable units and
  extension surfaces. Treating all of them as interchangeable ACP agents would
  discard strong artifact, UX, verification, and recovery capabilities while
  overstating protocol parity.
- **Options:**
  1. Rebuild the strongest competitor features inside Djinn — for: complete
     control / against: huge scope, ecosystem duplication, and slow learning.
  2. Standardize every integration on ACP — for: one adapter shape / against:
     Spec Kit is an artifact system, Vibe's advantage is UX, Codex has a richer
     native API, and current ACP implementations have uneven capabilities.
  3. Use asymmetric layers: protocol/native drivers for agent sessions,
     artifact interchange for Spec Kit/recipes, pattern adaptation for
     operator UX and policy, and independent internal evidence adapters — for:
     preserves each product's useful boundary while Djinn owns governance /
     against: multiple integration contracts and conformance suites.
- **Encouraged option:** 3 — it turns fragmentation into leverage without
  surrendering Djinn's contract layer. **Flip condition:** A mature protocol
  standard gains portable task graphs, typed evidence, recovery semantics,
  policy, and artifact interchange with conformance across the target products.
- **Consequences:** Integration architecture must explicitly classify a
  dependency as session protocol, native API, artifact exchange, UX pattern,
  or execution reference. Djinn owns signed scope, graph transitions,
  validation disposition, and delivery provenance in every case.
- **Evidence:** E-015 through E-023
- **Commits:** —
