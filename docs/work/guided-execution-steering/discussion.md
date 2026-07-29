# guided-execution-steering — discussion trail

Append-only, distilled record of the owner conversation. This preserves intent
and reasoning without turning the toolshed into a raw transcript archive.
Corrections and reversals get dated History entries; prior text is not deleted.

## 2026-07-28 — Initial problem

The owner described current Djinn as a strong autonomous machine:

- proposal becomes epics and tasks;
- agents execute until the work is complete;
- self-review and rejection loops work well;
- unlike day-to-day Claude, Codex, or Grok CLI sessions, the human has little
  opportunity to iterate, inspect, and redirect during task execution.

The initial request was to investigate whether CLI-like give-and-take could be
added without losing Djinn's autonomous execution strength.

## 2026-07-28 — Repository correction

Investigation showed that "Djinn does everything blindly at once" was too broad:

- proposal drafting, feedback, revision, sign-off, freeze, and reconciliation
  already provide human interaction before and around a build;
- the actual gap is the active task/session layer;
- `TaskSessionPage` is a read-only execution transcript;
- `SessionThread` hides user messages;
- task comments written as `user` are not selected as worker feedback.

The proposed feature focus moved from generic chat to a durable task-execution
steering channel.

## 2026-07-28 — Owner clarified the desired experience

The owner said human interaction should be optional and emphasized:

> steering the boat as we sail towards the sunset

The desired experience is not primarily an agent stopping to ask questions.
The human watches the work, notices an undesirable direction, and redirects the
active worker while it continues making progress.

This also affects:

- task size;
- deliverable shape;
- what information Djinn presents during execution;
- how progress and evidence become understandable to a person.

The investigation concluded that live steering is feasible at reply-loop safe
boundaries: after the current assistant/tool results are durable and before the
next provider request.

## 2026-07-29 — Owner required configurable ways of working

The owner rejected a one-size-fits-all replacement for the current workflow.
Djinn must support:

1. The existing autonomous working-machine path: queue work and let Djinn run
   until completion.
2. A guided path: observe active work and steer when the direction is wrong.

For guided work, every task must be checkable by the user. The owner's example
was API v0 work: dummy responses must be available so the user can exercise and
inspect the proposed contract before the full implementation exists.

## 2026-07-29 — Current synthesis

The working architecture separates two policies:

- **Interaction:** autonomous or guided.
- **Checkpoints:** final-only, publish-and-continue, or approval-required.

Friendly presets can expose Autonomous and Guided initially without making
those labels the permanent runtime schema.

Guided tasks separate:

- a stable deliverable contract: outcome, acceptance criteria, constraints,
  non-goals, verification, and review boundary;
- a mutable sailing plan: current approach, current step, next move,
  checkpoints, evidence, and steering history.

"Checkable" means a runnable, artifact-specific verification contract:

- API: schema-backed request and deterministic response/mock;
- UI: Storybook story, preview URL, or isolated fixture route;
- CLI: command, fixture, and expected output;
- data: seed, query, and invariant;
- infrastructure: plan/dry-run;
- library: executable example or consumer test;
- migration: before/after fixture plus rollback evidence.

Dummy responses not backed by a schema or deterministic fixture are rejected as
false confidence: the user would be approving invented JSON rather than a
contract.

Open decisions and questions live in `decisions.md` and `questions.md`.

## 2026-07-29 — Godfly and competitor review

The steelman survived: optional human steering can combine Djinn's asynchronous
throughput with the corrective power of an interactive CLI. It is valuable only
when interaction remains subordinate to the governed work graph.

The review killed three weaker assumptions:

- Generic interaction is not differentiation. Cursor, Claude Code, Codex,
  Copilot, and Devin already expose combinations of steer, queue, interrupt,
  preview, review, and parallel execution.
- Guided mode is not real if only the UI changes. Dispatch must leave enough
  time and capacity for a person to inspect and react.
- `Checkpoint` is overloaded. Djinn already uses it for task-attempt resume, and
  competitors use it for undo. User-checkable proof is a validation milestone.

The revised model has three separate contracts:

1. execution profile: autonomous or guided;
2. per-message intent: steer, enqueue, or interrupt;
3. validation policy: final-only, publish-and-continue, or approval-required.

Djinn's key difference is not an agent chat session. Its durable unit is the
versioned proposal and reconciled multi-project execution graph; sessions are
replaceable workers. The strongest extension is therefore graph-linked
steering provenance and validation evidence that survives worker/session
boundaries.

The competitive matrix and provisional verdict are in
`competitive-review.md`.

## 2026-07-29 — Fifteen-repository open-source review

The broader repository review materially narrowed Djinn's claimed difference.
Proposal decomposition, dependency execution, isolated worktrees, configurable
autonomy, live feedback, multi-agent delegation, review loops, and living specs
all exist in open source—just fragmented across different projects.

The closest overlaps are:

- Spec Kit for living specification, plan/task derivation, workflow gates,
  loops, fan-out/fan-in, pause/resume, and convergence;
- Cline Kanban for auto-starting dependency-linked worktree tasks and inline
  steering through diff comments;
- Vibe Kanban for task attempts, live approvals/follow-ups, review-to-rework,
  previews, subtasks, and multi-repo sessions;
- Plandex for independently configurable autonomy and version-controlled
  pending-change review;
- OpenHands Agent Canvas for provider-neutral, self-hosted, multi-backend agent
  control and scheduled/webhook automations.

The corrected claim is not that Djinn uniquely turns proposals into tasks. The
sampled repositories do not show the same complete combination of signed
proposal governance, runtime reconciliation of revisions against an in-flight
multi-project dependency graph, isolated replaceable workers, and automatic
role-based review/rejection. That is a sampled inference, not a market-wide
proof.

Gemini CLI also changed the routing recommendation: it classifies steering as
new work or extra context before next-turn injection. Djinn should borrow the
fluidity but retain a hard confirmation gate before a classifier can mutate the
proposal/task contract (D-009).

The full pinned-revision matrix is in `open-source-review.md`.

## 2026-07-29 — Deep feature teardown corrections

The in-depth pass found two material omissions in the first repository matrix.

First, current Codex goes beyond steer/queue/interrupt: official documentation
shows long-running goals, pause/resume and constraint changes, visible parallel
subagents, worktree handoff, structured non-interactive events, and layered
sandbox/approval policy. Djinn remains stronger at governed work graphs but is
further behind on interactive operation and security surfaces than the short
matrix implied.

Second, Kilo's documented Gas Town product closely mirrors Djinn orchestration:
high-level work becomes dependency-graph convoys; a reconciler dispatches
parallel worktree workers; an independent refinery reviews, rejects, and
escalates; multi-repository rigs share a town. However, the inspected open
repository contains the Gas Town documentation and assets, not its platform
implementation. It is a serious product threat but not currently code Djinn can
directly reuse from that repository.

ACP adoption across seven inspected repositories creates an adaptation path.
Djinn should keep its native runtime but put workers behind a capability-aware
session-driver contract, adding ACP and Codex app-server adapters rather than
forking every agent runtime (D-010).

The detailed feature, strength, weakness, leverage, and Djinn-better/worse
profiles are in `open-source-deep-dive.md`.

## 2026-07-29 — Cross-competitor difference and leverage synthesis

The repositories are not interchangeable agent implementations. Their durable
units differ: conversation, task attempt, plan, specification artifact,
persistent agent memory, orchestration graph, or Djinn's signed proposal plus
reconciled multi-project graph.

That difference determines how Djinn should exploit them:

- drive session-first coding agents through capability-negotiated native or ACP
  worker adapters;
- compile Spec Kit artifacts into Djinn proposals and graphs;
- adapt Vibe/Cline Kanban operator UX rather than importing their board as the
  source of truth;
- borrow Plandex/Continue policy and history concepts;
- embed Aider's rapid validation rhythm and gptme's isolated-verifier pattern;
- use Gas Town as a competitive acceptance suite until reusable implementation
  evidence exists.

D-011 records the resulting asymmetric integration strategy. The full map and
prioritized adoption sequence are in
`competitor-difference-leverage-map.md`.

## 2026-07-29 — The feature boundary became a Guided Execution Cockpit

The owner identified interaction/developer feedback and visibility, previews,
reviews, and backend management as Djinn's largest product gap.

The repository pass confirmed that this should not be implemented as a chat box:

- durable history and live session output already exist;
- lifecycle progress is already emitted but not presented;
- existing CI/review and runtime state are split across other surfaces;
- task comments do not reach the worker;
- failure arbitration directives are the wrong lifecycle for normal guidance;
- the reply loop does have a safe next-turn injection seam;
- the current global event stream is unauthenticated/unfiltered in code and must
  not carry new sensitive guidance or validation evidence as-is.

The resulting `guided-execution-cockpit-spec.md` defines one task-level surface
for execution feed, steering receipts, validation milestones, existing
review/CI, and run/backend state. It sequences the work as a secure read-only
cockpit, native safe-boundary steering, an API-v0 fixture milestone, then guided
policy/pacing. Generic live worker port forwarding and mid-run backend switching
are explicitly deferred.

## 2026-07-29 — Market position after the cockpit

The cockpit changes Djinn from a strong but operationally opaque autonomous
orchestrator into a potential governed execution control plane for AI software
delivery.

The recommended category is not coding agent or agent Kanban board. Djinn should
sit above coding runtimes and own signed intent, coordinated cross-project work,
steering provenance, checkable evidence, and enforced review.

The market review also set a hard limit on the claim: interaction, previews,
parallel worktrees, diffs, review, modes, and agent dashboards are already table
stakes. If Djinn ships only a polished cockpit and composer, it becomes Vibe
Kanban with extra paperwork. The advantage exists only when interaction controls
and explains the governed proposal graph.

The proposed message is:

> Djinn is the governed execution control plane for AI software delivery. It
> turns signed proposals into coordinated work across repositories and agents,
> while giving teams live visibility, safe steering, checkable evidence, and
> enforced review.

The detailed category, competitive threats, customer wedge, strengths,
weaknesses, messaging, and proof requirements are in
`market-positioning.md`.
