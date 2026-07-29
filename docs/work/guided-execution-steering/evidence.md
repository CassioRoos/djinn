# guided-execution-steering — evidence

Every measurement that lands **here** needs its **reproduction command** —
a number without its query is trivia. Evidence may also live in **PRs, CI,
mean-qa ledgers, monitors** — if so, record a short pointer (link/SHA) rather
than pasting novels into STATE.md.

Grades: **MEASURED** · **CONFIRMED** · **REPORTED** · **UNRESOLVED**
(see [../TOOLSHED.md](../TOOLSHED.md)). Lineage: adapted from
intelligence-community analytic-confidence standards (ICD 203) and SRE
postmortem "verifiable data" norms — our adaptation, not an industry standard.

**Hygiene (hard rule):** aggregates, presence counts, type shapes, masked
patterns only. No production payload values, no customer identifiers, no PII.

<!-- Record skeleton:

### E-001 — <one-line finding>
- **Date:** YYYY-MM-DD · **Grade:** MEASURED · **Source:** <DB/Datadog/S3/code file:line / PR>
- **Reproduce:**
  ```
  <the exact query/command or PR check name>
  ```
- **Result:** <masked/aggregate summary>
- **Caveats:** <scope limits, sampling, timing>
-->

### E-001 — Proposal and build-spec interaction already exists
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba README.md | sed -n '24p;54,70p'
  nl -ba server/crates/djinn-core/src/models/proposal.rs | sed -n '42,87p'
  nl -ba server/crates/djinn-coordinator/src/rules.rs | sed -n '392,427p'
  ```
- **Result:** Proposals are living, revisioned specs; builds can be frozen or
  reconciled after proposal changes. The missing interaction is not proposal
  discussion.
- **Caveats:** This confirms code and documented behavior, not production UX.

### E-002 — Active task sessions are observation-only
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba ui/src/pages/TaskSessionPage.tsx | sed -n '298,312p'
  nl -ba ui/src/components/SessionThread.tsx | sed -n '228,252p'
  ```
- **Result:** The page renders `SessionThread` without a composer, and the
  renderer explicitly returns `null` for user messages.
- **Caveats:** Other chat surfaces exist, but they are not attached to the active
  task worker.

### E-003 — Reply loop has a safe between-turn injection seam
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-slot/src/reply_loop/turn.rs \
    | sed -n '779,900p;1389,1412p;1735,1741p'
  ```
- **Result:** Assistant and tool-result messages are persisted before the loop
  returns to its head and constructs the next provider request.
- **Caveats:** There is no steering claim/delivery implementation yet, and
  terminal branches require a late-message guard.

### E-004 — Conversation state is durably reconstructable
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-db/src/repositories/session_message.rs \
    | sed -n '228,242p;329,367p'
  ```
- **Result:** Session messages can be inserted individually and conversations
  loaded with completed compaction-boundary projection.
- **Caveats:** Durable messages alone do not prove full mid-stage worker
  pause/resume correctness.

### E-005 — Task comments are not a steering channel
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-control-plane/src/tools/task_tools/mod.rs \
    | sed -n '720,755p'
  nl -ba server/crates/djinn-slot/src/helpers/feedback.rs | sed -n '5,25p'
  ```
- **Result:** Humans can add `user` comments, but the worker feedback selector
  includes only lead/PM/architect/reviewer/verification roles.
- **Caveats:** Spoofing a privileged actor role is not an acceptable product
  contract.

### E-006 — Existing configuration and task metadata need a separate policy type
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-db/src/repositories/project.rs | sed -n '9,26p'
  nl -ba server/crates/djinn-core/src/models/task.rs \
    | sed -n '455,465p;539,584p'
  ```
- **Result:** Project configuration is already a persisted control-plane seam.
  `TaskExecutionContext` is a single tagged special-purpose enum, so workflow
  interaction/checkpoint policies should not be inferred from labels or forced
  into that mutually exclusive context.
- **Caveats:** The final storage layout remains Q-001.

### E-007 — Codex separates steer, queue, and interrupt intents
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** OpenAI Codex source documentation
- **Reproduce:**
  ```sh
  curl -fsSL https://raw.githubusercontent.com/openai/codex/main/codex-rs/app-server/README.md \
    | rg -n 'turn/steer|turn/interrupt|expectedTurnId'
  curl -fsSL https://raw.githubusercontent.com/openai/codex/main/codex-rs/tui/tooltips.txt \
    | rg -n 'queue a message'
  ```
- **Result:** The protocol exposes same-turn steering with expected-turn
  identity and a separate interrupt operation; the TUI documents a distinct
  queue action for future work.
- **Caveats:** Prior art informs the contract but does not prove Djinn should
  copy the exact keyboard/UI behavior.

### E-008 — Owner requires optional guided work and checkable task slices
- **Date:** 2026-07-29 · **Grade:** REPORTED · **Source:** owner discussion
- **Reproduce:**
  ```sh
  sed -n '1,260p' docs/work/guided-execution-steering/discussion.md
  ```
- **Result:** Preserve autonomous execution; add optional live steering; require
  guided tasks to produce user-checkable artifacts, including schema-backed
  dummy API responses for v0-style slices.
- **Caveats:** Exact policy names, inheritance, gating, and verification schema
  are not yet owner-approved.

### E-009 — Copilot separates autonomy mode from steering delivery
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** GitHub documentation
- **Reproduce:**
  ```sh
  curl -fsSL https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions \
    | rg -n 'Interactive|Plan|Autopilot'
  curl -fsSL https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/steering-and-queueing \
    | rg -n 'immediate|enqueue|FIFO|next LLM request'
  ```
- **Result:** Copilot exposes Interactive, Plan, and Autopilot session modes
  separately from immediate steering and FIFO enqueue semantics. A steer that
  misses the active turn falls back to the regular queue.
- **Caveats:** GitHub's SDK and app are related but distinct surfaces.

### E-010 — Boundary steering, queueing, and interruption are converging patterns
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** Cursor and GitHub documentation
- **Reproduce:**
  ```sh
  curl -fsSL https://cursor.com/changelog/1-4 \
    | rg -n 'steer|queue|interrupt|tool call'
  curl -fsSL https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents \
    | rg -n 'steer|tool call|Stop'
  ```
- **Result:** Cursor and Copilot apply steering at tool/turn boundaries, expose
  future queueing or stopping separately, and preserve completed work.
- **Caveats:** UX shortcuts and exact cancellation guarantees differ.

### E-011 — Preview and verification UX are table stakes, not a unique moat
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** Anthropic documentation
- **Reproduce:**
  ```sh
  curl -fsSL https://code.claude.com/docs/en/desktop \
    | rg -n 'preview|verify|API endpoints|Diff'
  curl -fsSL https://code.claude.com/docs/en/checkpointing \
    | rg -n 'checkpoint|rewind|Bash'
  ```
- **Result:** Claude exposes live app preview, automated verification, backend
  endpoint testing, and diff review. Its `checkpoint` term means undo/rewind,
  strengthening the case for Djinn's `validation_milestone` naming.
- **Caveats:** These capabilities are desktop/session-local rather than a
  durable multi-project work-graph contract.

### E-012 — Managed Devin is the closest orchestration competitor
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** Devin documentation
- **Reproduce:**
  ```sh
  curl -fsSL https://docs.devin.ai/work-with-devin/advanced-capabilities \
    | rg -n 'coordinator|isolated|monitor|message|pause|stop|conflict'
  curl -fsSL https://docs.devin.ai/integrations/jira \
    | rg -n 'follow-up|existing session|comment'
  ```
- **Result:** Devin can decompose large work, launch isolated parallel workers,
  monitor/message/pause them, and route issue comments to existing sessions.
  Multi-agent autonomy plus live messaging is therefore not unique to Djinn.
- **Caveats:** Public documentation does not establish proposal-version
  reconciliation semantics equivalent to Djinn's.

### E-013 — Djinn's durable unit is the governed work graph
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba README.md | sed -n '24,26p;54,70p;102p'
  nl -ba server/crates/djinn-core/src/models/proposal.rs | sed -n '42,87p'
  nl -ba server/crates/djinn-coordinator/src/rules.rs | sed -n '385,427p'
  ```
- **Result:** Djinn centers a signed, revisioned proposal that graduates into a
  cross-project dependency graph, reconciles later proposal revisions against
  that graph, and assigns isolated role-specific workers/reviewers. Sessions are
  replaceable executors inside that control plane.
- **Caveats:** This is an architectural differentiator, not proof of commercial
  defensibility or superior UX.

### E-014 — Guided mode requires dispatch pacing, not only a composer
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-core/src/models/user_settings.rs | sed -n '139,177p'
  nl -ba server/crates/djinn-coordinator/src/dispatch/task_dispatch.rs \
    | sed -n '2824,2900p'
  ```
- **Result:** Dispatch already fills multiple per-model and per-lane capacity
  slots. No proposal/build-level guided pacing or inspection-window constraint
  exists, so UI-only steering can become stale before a person reacts.
- **Caveats:** User studies are still needed to choose the initial guided
  concurrency limit.

### E-015 — Fifteen active open-source repositories were inspected at pinned revisions
- **Date:** 2026-07-29 · **Grade:** MEASURED · **Source:** GitHub repositories
- **Reproduce:**
  ```sh
  for item in \
    openai/codex:main Aider-AI/aider:main cline/cline:main \
    cline/kanban:main Kilo-Org/kilocode:main OpenHands/OpenHands:main \
    continuedev/continue:main aaif-goose/goose:main \
    anomalyco/opencode:dev plandex-ai/plandex:main \
    BloopAI/vibe-kanban:main SWE-agent/mini-swe-agent:main \
    github/spec-kit:main gptme/gptme:master \
    google-gemini/gemini-cli:main
  do
    repo=${item%%:*}; ref=${item##*:}
    gh api "repos/$repo/commits/$ref" \
      --jq '[.sha[0:12],.commit.committer.date,.html_url] | @tsv'
  done
  ```
- **Result:** All 15 selected repositories were public, unarchived, and carried
  MIT or Apache-2.0 repository licenses at inspection time. Exact revisions and
  source paths are recorded in `open-source-review.md`.
- **Caveats:** Repository-level licenses can contain directory exceptions.
  Activity and behavior may drift after the pinned revisions.

### E-016 — Open-source agents separate autonomy, permissions, and interaction
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** pinned repository documentation
- **Reproduce:**
  ```sh
  gh api repos/plandex-ai/plandex/contents/docs/docs/core-concepts/autonomy.md \
    -H 'Accept: application/vnd.github.raw+json' | rg 'None|Basic|Plus|Semi|Full'
  gh api repos/aaif-goose/goose/contents/documentation/docs/guides/managing-tools/goose-permissions.md \
    -H 'Accept: application/vnd.github.raw+json' | rg 'Autonomous|Manual Approval|Smart Approval|Chat Only'
  gh api repos/google-gemini/gemini-cli/contents/docs/cli/model-steering.md \
    -H 'Accept: application/vnd.github.raw+json' | rg 'next turn|new task|extra context'
  ```
- **Result:** Plandex independently configures five autonomy levels; Goose
  exposes four permission postures; Gemini injects active steering on the next
  turn and classifies the hint as new work or context.
- **Caveats:** The products use different terms and persistence scopes.

### E-017 — Open-source task boards already combine graph execution and feedback
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** Cline Kanban and Vibe Kanban
- **Reproduce:**
  ```sh
  gh api repos/cline/kanban/readme \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'dependency chains|auto-start|worktree|comments|resume ID'
  gh api repos/BloopAI/vibe-kanban/contents/docs/core-features/monitoring-task-execution.mdx \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'real-time|approval|follow-up|cleanup'
  gh api repos/BloopAI/vibe-kanban/contents/docs/core-features/reviewing-code-changes.mdx \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'In Review|comments|In Progress'
  ```
- **Result:** Cline Kanban links worktree-backed cards into auto-starting
  dependency chains and returns inline diff comments to agents. Vibe Kanban
  exposes live execution, approvals, follow-ups, and a review-feedback-rework
  loop over task attempts.
- **Caveats:** Cline Kanban labels itself a research preview. Neither source
  establishes signed proposal reconciliation equivalent to Djinn.

### E-018 — Spec Kit now overlaps Djinn's specification and workflow semantics
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** GitHub Spec Kit
- **Reproduce:**
  ```sh
  gh api repos/github/spec-kit/contents/docs/reference/workflows.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'human checkpoints|loops|fan-out|fan-in|paused|resume'
  gh api repos/github/spec-kit/contents/docs/guides/evolving-specs.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'specify.plan|specify.tasks|specify.implement|specify.converge|Living Spec'
  gh api repos/github/spec-kit/contents/templates/tasks-template.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'independently|Independent Test|parallel|Checkpoint'
  ```
- **Result:** Spec Kit supports living specs, spec-to-plan-to-task derivation,
  convergence loops, independently testable story slices, human workflow gates,
  fan-out/fan-in, loops, and exact-step pause/resume.
- **Caveats:** Spec Kit is primarily an agent-agnostic artifact/workflow harness,
  not proof of a distributed multi-project execution/reconciliation control
  plane.

### E-019 — Kilo documents a close orchestration analog but its implementation is absent
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** Kilo Code repository tree and docs
- **Reproduce:**
  ```sh
  gh api 'repos/Kilo-Org/kilocode/git/trees/main?recursive=1' \
    --jq '.tree[].path' | rg -i 'gastown|convoy|polecat|refinery|bead'
  gh api repos/Kilo-Org/kilocode/contents/packages/kilo-docs/pages/code-with-ai/gastown/concepts.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'directed graph|dependencies|Reconciler|Polecats|Refinery|multiple rigs'
  ```
- **Result:** Kilo's docs describe beads, dependency-graph convoys, staged
  execution, multi-repository rigs, a reconciler, parallel worktree workers, an
  independent refinery reviewer, rejection/revision loops, bounded retries, and
  escalation. In the inspected repository tree, `gastown` matches were limited
  to documentation, diagrams, and images; the platform implementation was not
  present.
- **Caveats:** This is strong product-feature evidence but not reusable
  open-source implementation evidence. A separate repository or service may
  contain code not included in this snapshot.

### E-020 — Spec Kit leaves spec persistence and cross-project reconciliation to teams
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** GitHub Spec Kit
- **Reproduce:**
  ```sh
  gh api repos/github/spec-kit/contents/docs/concepts/spec-persistence.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'does not force|manually|silent divergence|Living Spec'
  gh api repos/github/spec-kit/contents/docs/guides/monorepo.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'independent Spec Kit projects|does not provide|shared root repository'
  ```
- **Result:** Spec Kit names multiple persistence models but deliberately does
  not enforce one; flow-back reconciliation is manual. Monorepo member projects
  are independent and have no built-in constitution inheritance. This preserves
  Djinn's advantage in runtime-enforced revision reconciliation across a global
  proposal graph.
- **Caveats:** Teams can build custom Spec Kit workflows and overlays that close
  parts of this gap.

### E-021 — ACP is a convergence point, not a complete orchestration contract
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** eight repository trees and protocol docs
- **Reproduce:**
  ```sh
  for item in \
    cline/cline:main OpenHands/OpenHands:main aaif-goose/goose:main \
    gptme/gptme:master google-gemini/gemini-cli:main \
    Kilo-Org/kilocode:main anomalyco/opencode:dev continuedev/continue:main
  do
    repo=${item%%:*}; ref=${item##*:}
    count=$(gh api "repos/$repo/git/trees/$ref?recursive=1" \
      --jq '.tree[].path' | rg -i '(^|/)(acp|agent-client-protocol)' | wc -l)
    printf '%s %s\n' "$repo" "$count"
  done
  gh api repos/google-gemini/gemini-cli/contents/docs/cli/acp-mode.md \
    -H 'Accept: application/vnd.github.raw+json' \
    | rg 'newSession|loadSession|prompt|cancel|setSessionMode|file system'
  ```
- **Result:** Cline, OpenHands, Goose, gptme, Gemini CLI, Kilo, and OpenCode
  contain ACP integration; Continue did not at the inspected revision. Gemini's
  adapter exposes session creation/load, prompt, cancel, mode change, and
  client-proxied filesystem access. Maturity varies: gptme documents tool
  reporting, cancellation, and persistence as unfinished phases.
- **Caveats:** Path presence is not conformance. Each adapter needs executable
  capability tests before Djinn depends on it.

### E-022 — Djinn's current strength and weakness split is visible in code
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba README.md | sed -n '24,26p;54,76p;102p'
  nl -ba server/crates/djinn-core/src/models/proposal.rs | sed -n '42,105p'
  nl -ba server/crates/djinn-coordinator/src/rules.rs | sed -n '385,435p'
  nl -ba ui/src/pages/TaskSessionPage.tsx | sed -n '298,310p'
  nl -ba ui/src/components/SessionThread.tsx | sed -n '228,251p'
  ```
- **Result:** Djinn has version-anchored proposal governance, multi-project
  targets, runtime graph reconciliation, isolated Kubernetes workers, and
  role-separated review. The active task UI remains observation-only and hides
  user messages, confirming that governance is strong while guided execution is
  materially behind the reviewed session-first products.
- **Caveats:** README claims require end-to-end tests before being treated as
  production reliability measurements.

### E-023 — The repositories optimize different durable units and connection surfaces
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** pinned repository review
- **Reproduce:**
  ```sh
  sed -n '1,175p' docs/work/guided-execution-steering/open-source-review.md
  sed -n '1,240p' \
    docs/work/guided-execution-steering/competitor-difference-leverage-map.md
  ```
- **Result:** The inspected products cluster around session-first agents,
  agent boards/control centers, specification/workflow systems, autonomous
  agent kernels, and full orchestration. Their best Djinn connection therefore
  differs: protocol adapter, native structured API, artifact interchange,
  UX/pattern adaptation, internal execution reference, or competitive
  acceptance suite. A universal integration strategy would erase meaningful
  capability and trust-boundary differences.
- **Caveats:** The archetypes are analytical groupings, not claims made by the
  projects themselves. Individual products cross cluster boundaries.

### E-024 — The task UI already has durable and live read paths but discards interaction
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba ui/src/pages/TaskSessionPage.tsx | sed -n '298,310p'
  nl -ba ui/src/components/SessionThread.tsx | sed -n '228,251p'
  nl -ba ui/src/hooks/useSessionMessages.ts | sed -n '167,224p;338,401p'
  ```
- **Result:** The page renders only `SessionThread`; user-role messages are
  hidden. `useSessionMessages` already hydrates a durable task timeline and
  merges live `session_message` SSE updates, so a cockpit can extend one
  existing read model instead of creating a parallel chat history.
- **Caveats:** The timeline does not yet expose task runs, attempts, validation
  milestones, or runtime capabilities.

### E-025 — Lifecycle progress reaches the UI store but has no consumer
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  rg -n 'lifecycle_step|lifecycle\.step' ui/src --glob '!api/generated/**'
  nl -ba server/crates/djinn-runtime/src/stream.rs | sed -n '41,73p'
  ```
- **Result:** The exhaustive SSE contract dispatches `lifecycle.step` into the
  store, but no hook or component subscribes to it. Runtime stage markers
  already name workspace attach, cargo seed, context build, session creation,
  and first reply-loop turn. Surfacing them is a low-risk visibility win.
- **Caveats:** These coarse markers do not replace detailed tool or attempt
  state.

### E-026 — The native reply loop has the required safe steering boundary
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-slot/src/reply_loop/turn.rs \
    | sed -n '663,675p;779,905p;1389,1415p;1735,1743p'
  ```
- **Result:** Conversation messages are durable, the loop constructs the next
  provider request at its head, and assistant/tool-result messages are persisted
  before returning there. A pending direction can be atomically appended after
  prior results are durable and before the next provider stream.
- **Caveats:** The reply-loop context does not directly carry a task-attempt id;
  the host/repository boundary must resolve and verify the authoritative active
  target.

### E-027 — Existing comments and arbitration directives are wrong steering ledgers
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-control-plane/src/tools/task_tools/mod.rs \
    | sed -n '720,755p'
  nl -ba server/crates/djinn-slot/src/helpers/feedback.rs | sed -n '1,30p'
  nl -ba server/crates/djinn-db/src/repositories/task_arbitration.rs \
    | sed -n '1,80p;300,340p'
  ```
- **Result:** Task comments accept client-supplied actor fields and normal user
  comments are excluded from worker feedback. Arbitration directives are
  exactly-once startup instructions tied to failure hold cycles. Neither
  provides ordered, repeatable, active-turn human steering semantics.
- **Caveats:** Their implementation patterns—durability, conditional updates,
  and activity visibility—remain useful prior art.

### E-028 — The current global session event stream is not a safe cockpit boundary
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/src/server/mod.rs | sed -n '45,67p'
  nl -ba server/src/sse.rs | sed -n '262,286p'
  nl -ba ui/src/hooks/useEventSource.ts | sed -n '186,201p'
  ```
- **Result:** `/events` is registered directly, its handler accepts no request
  headers or authentication result, subscribes to the global broadcast bus, and
  the UI explicitly describes it as unfiltered. Adding human directions or
  validation evidence to that stream without authentication and task scoping
  would widen an existing information-exposure boundary.
- **Caveats:** Deployment network controls may reduce external reachability, but
  they do not provide application-level task authorization.

### E-029 — Runtime/backend visibility can reuse existing abstractions but switching cannot
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-runtime/src/session_runtime.rs | sed -n '103,186p'
  nl -ba server/crates/djinn-runtime/src/stream.rs | sed -n '15,89p'
  ```
- **Result:** `SessionRuntime` already defines infrastructure prepare, attach,
  cancel, teardown, death-watch, and diagnostic capture; the duplex stream
  already carries assistant, tool, stage, and terminal events. This is enough
  to expose runtime health and stop controls. It is not an agent-session
  protocol and does not support mid-run provider/backend switching.
- **Caveats:** External agent interoperability remains the separate D-010
  `WorkerSessionDriver` decision.

### E-030 — The current composed timeline is unbounded for long-lived cockpit use
- **Date:** 2026-07-29 · **Grade:** CONFIRMED · **Source:** current repository
- **Reproduce:**
  ```sh
  nl -ba server/crates/djinn-control-plane/src/tools/session_tools/mod.rs \
    | sed -n '645,724p;756,780p'
  ```
- **Result:** `task_timeline` lists every task session, exhausts every bounded
  memory-revision page for each session, and bulk-loads all session messages.
  Adding directions, milestones, attempts, reviews, and runtime history to the
  same unpaged response would make guided task history progressively slower and
  larger.
- **Caveats:** No production volume measurement was found; the scaling risk is
  structural and still needs a representative latency/size test.
