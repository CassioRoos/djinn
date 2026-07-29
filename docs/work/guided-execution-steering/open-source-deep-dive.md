# Open-Source Agent Orchestration Deep Dive

Date: 2026-07-29

This review compares Djinn with fifteen open-source agent products and
frameworks. It focuses on the product gap under investigation: preserving
Djinn's durable proposal-to-delivery machine while adding an optional guided
mode in which a human can inspect, validate, and steer work as it happens.

The comparison is based on pinned repository source and documentation, not
marketing summaries. Scores are analytical shorthand, not benchmark results:

- `0`: not evidenced in the inspected sources
- `1`: incidental or very limited
- `2`: partial
- `3`: credible
- `4`: strong
- `5`: defining, enforced capability

## Scorecard

| Product | Contract governance | Execution graph | Steering | Autonomy policy | Isolation | Verification | Durability | Multi-repo/control plane |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Djinn current** | **5** | **5** | **0** | 2 | **5** | 4 | 4 | **5** |
| Codex | 1 | 2 | **5** | **5** | 4 | 4 | 4 | 2 |
| Aider | 1 | 1 | **5** | 3 | 1 | 4 | 3 | 1 |
| Cline | 2 | 3 | **5** | 4 | 4 | 4 | **5** | 2 |
| Cline Kanban | 2 | 4 | 4 | 4 | **5** | 4 | 4 | 1 |
| Kilo Code / Gas Town | 2 | **5** | 4 | **5** | **5** | **5** | 4 | 4 |
| OpenHands | 1 | 3 | 4 | 4 | **5** | 3 | 4 | 3 |
| Continue | 1 | 2 | **5** | **5** | 2 | 3 | 4 | 1 |
| Goose | 2 | 3 | **5** | **5** | 3 | 4 | 4 | 2 |
| OpenCode | 1 | 3 | **5** | **5** | 3 | 3 | 4 | 1 |
| Plandex | 3 | 3 | 4 | **5** | 2 | **5** | **5** | 2 |
| Vibe Kanban | 2 | 3 | **5** | 4 | **5** | **5** | 4 | 4 |
| mini-SWE-agent | 1 | 1 | 4 | 4 | 2 | 3 | 4 | 1 |
| Spec Kit | 4 | **5** | 3 | 4 | 3 | **5** | **5** | 2 |
| gptme | 2 | 3 | 4 | 4 | 4 | **5** | **5** | 2 |
| Gemini CLI | 3 | 3 | **5** | **5** | 4 | 4 | **5** | 1 |

The Kilo scores include the documented Gas Town product. The inspected
`Kilo-Org/kilocode` tree contains its concepts, guides, and diagrams, but not
the Gas Town orchestration implementation. Treat it as validated competitive
direction, not reusable open-source code, until that implementation is
published or located.

## What the scorecard says

Djinn is not behind because its autonomous loop is weak. It is behind because
the loop is opaque while it is running. Its unusual strengths are the signed
proposal contract, global multi-repository scope, durable graph, runtime
reconciliation, isolated execution, and explicit review roles. Most competitors
have a better conversation with the human but a weaker definition of what the
whole system promised to deliver.

The strongest product direction is therefore not to turn Djinn into another
terminal coding agent. It is to make its existing control plane observable and
steerable without weakening the contract.

## 1. OpenAI Codex

### Key features

- Interactive sessions support follow-up steering, queueing, interruption,
  approval policy, and resumable work.
- Long-running goals can be steered, paused, resumed, and edited.
- Parallel subagents are visible as separate threads in the app and IDE, with
  local CLI switching through `/agent`.
- Worktrees isolate parallel work, and handoff preserves context between local
  and cloud execution.
- `codex exec` exposes non-interactive JSONL events and schema-constrained
  output for automation.
- Local and cloud execution use layered sandbox, network, and approval
  controls.

### Strong points

Codex currently provides the clearest example of human steering during
long-running agent work. Interaction is not a separate review ceremony: the
user can change direction while execution remains live. Its permission and
sandbox model is also substantially more legible than Djinn's current
provider/model configuration.

### Weak points

Codex does not provide Djinn's signed, revision-anchored delivery contract or
runtime reconciliation of a global multi-repository proposal. Goals, plans,
threads, and worktrees coordinate sessions; they do not constitute an enforced
portfolio graph with proposal signoff and merged-work reconciliation.

### What Djinn should lean on

- Copy the interaction semantics: steer, queue, interrupt, pause, resume, and
  expose active sub-work.
- Add a Codex app-server adapter behind a common worker-session interface.
- Reuse structured event streams rather than scraping terminal output.
- Model approval policy separately from interaction frequency.

### Where Djinn is better

Djinn owns the cross-repository contract and the complete proposal-to-epic-to-
task lifecycle. It also reconciles the entire durable graph when proposal
revisions land.

### Where Djinn is worse

There is no task composer in the active session page, user messages are hidden,
and the operator cannot steer a running task. Djinn also lacks Codex's
fine-grained sandbox/approval presentation and mature interactive surfaces.

Sources: [Codex repository](https://github.com/openai/codex),
[Codex multi-agent documentation](https://developers.openai.com/codex/multi-agent/),
[Codex non-interactive mode](https://developers.openai.com/codex/noninteractive/)

## 2. Aider

### Key features

- Distinct code, ask, architect, and help chat modes.
- Per-message mode changes and sticky session modes.
- Automatic linting and testing after edits, with optional automatic repair.
- Git-native commits, diffs, undo, dirty-worktree isolation, and command
  execution.
- A tight edit-run-test-discuss loop optimized for one developer in a terminal.

### Strong points

Aider's feedback loop is brutally simple and effective. The user always knows
what changed, can immediately run a command or test, and can undo the agent's
commit. Architect mode also separates reasoning from direct implementation
without constructing a heavyweight workflow engine.

### Weak points

It is primarily a repository-local pair programmer. There is no durable
multi-task dependency graph, proposal governance, distributed scheduling,
cross-repository orchestration, or independent reviewer role.

### What Djinn should lean on

- Make lint, test, and verification results first-class feedback events.
- Provide a compact diff/test/undo interaction near every guided task.
- Allow a per-message interaction intent such as question, direction, or
  requested change without mutating the signed acceptance contract.

### Where Djinn is better

Djinn coordinates far larger work, persists its state centrally, isolates
workers, and has explicit planning and review roles.

### Where Djinn is worse

The basic human feedback loop is much slower and less transparent. Aider makes
the current change and its validation obvious; Djinn currently makes the user
wait for the machine's final state.

Source: [Aider repository](https://github.com/Aider-AI/aider)

## 3. Cline

### Key features

- Persistent task sessions with Plan and Act modes.
- Interrupt, resume, and mid-task guidance.
- Approval controls around tool use.
- Checkpoints built from a shadow Git repository after tool operations.
- Restore files, conversation state, or both.
- Persistent multi-agent teams and scheduled agents are now part of the product
  direction.

### Strong points

Cline treats recovery as a normal interaction, not an emergency. The checkpoint
model lets a user experiment, inspect, and retreat. Plan/Act also gives the user
a clear control boundary before code-changing behavior begins.

### Weak points

Shadow Git adds storage and state-complexity costs. Cline tasks remain
session-centric rather than governed by an immutable acceptance contract and a
global delivery graph.

### What Djinn should lean on

- Add execution snapshots and replay points around meaningful task events.
- Separate “restore workspace” from “restore conversation/control state.”
- Make Plan versus Act an interaction capability, not a new Djinn workflow
  status.

### Where Djinn is better

Djinn has stronger organizational governance, dependency orchestration,
cross-repository ownership, and independent review.

### Where Djinn is worse

It lacks a user-visible checkpoint and recovery experience and cannot accept
direction while a task is active.

Source: [Cline repository](https://github.com/cline/cline)

## 4. Cline Kanban

### Key features

- Kanban cards execute in isolated Git worktrees.
- Dependency chains can automatically start newly unblocked work.
- Multiple coding agents can be run from one board.
- Live sessions, diffs, comments, resume identifiers, and research previews.
- Per-card verification and human inspection.

### Strong points

Cline Kanban makes parallel work legible. Worktrees, card state, dependency
progress, diffs, and feedback share one surface. This is close to the guided
experience Djinn needs.

### Weak points

The board is the control model. It lacks Djinn's signed global proposal and
runtime revision reconciliation. Its isolation also inherits worktree
collisions around ports, caches, and external processes.

### What Djinn should lean on

- Copy the card-level live session, scoped diff, and inline comment experience.
- Expose dependency-unblock events and automatically started work.
- Add a “research or preview before implementation” task phase when valuable.

### Where Djinn is better

Djinn's scheduler and Kubernetes job isolation are stronger for durable,
multi-repository execution, and its graph is derived from a governed proposal.

### Where Djinn is worse

Its web UI does not make live work inspectable or steerable and does not provide
an integrated validation surface.

Source: [Cline Kanban repository](https://github.com/cline/kanban)

## 5. Kilo Code and Gas Town

### Key features

- A Town stores durable work state and coordinates one or more repository rigs.
- Beads move through open, in-progress, in-review, closed, and failed states.
- Convoys are dependency graphs of beads and can be staged.
- Polecats perform parallel work in isolated worktrees.
- A Refinery independently reviews work and can request revision/resubmission.
- A Mayor coordinates decomposition and high-level execution.
- A Reconciler processes events, rules, actions, and invariants.
- Review gates can be automated, human, or mixed; evidence and acceptance
  criteria are explicit.

### Strong points

This is the closest conceptual competitor to Djinn. It combines a durable
dependency graph, parallel isolated workers, orchestration roles, independent
review, evidence, and a user-facing control experience. Its terminology is
different, but the shape is unmistakably similar.

### Weak points

The critical limitation is evidentiary: the inspected open-source Kilo tree
documents Gas Town but does not include its orchestration source. The Mayor
documentation also acknowledges that complex multi-repository coordination may
require manual coordination between towns. Acceptance evidence is strong, but
the proposal-level revision/signoff contract is weaker than Djinn's.

### What Djinn should lean on

- Treat Gas Town as a competitive product specification, not a code dependency.
- Adopt explicit event/rule/action/invariant thinking for guided execution.
- Require reviewer independence and user-checkable evidence.
- Show convoy/graph staging and refinery revision cycles in the operator UI.

### Where Djinn is better

Djinn's inspected implementation is open and real: global proposal targets,
revision-anchored signoff, durable epics/tasks/attempts, Kubernetes workers,
reviewer rejection, and runtime reconciliation are present in code.

### Where Djinn is worse

Gas Town describes a more complete operator experience, explicit evidence
model, configurable gates, and visible parallel worker metaphor. If Kilo ships
the documented implementation, it becomes the most direct product threat.

Sources: [Kilo Code repository](https://github.com/Kilo-Org/kilocode),
[Gas Town concepts](https://kilo.ai/docs/code-with-ai/gastown/concepts),
[Gas Town code review](https://kilo.ai/docs/code-with-ai/gastown/code-review)

## 6. OpenHands

### Key features

- A self-hosted, provider-neutral agent control surface.
- Local, virtual-machine, and cloud backends.
- Conversation lifecycle controls including pause and stop.
- Scheduled and webhook-triggered automations.
- Agent Client Protocol integration and backend registry.
- Task tracking and multiple execution environments.

### Strong points

OpenHands is strong where Djinn is currently narrow: provider neutrality,
backend choice, automation triggers, and a general-purpose control-center
experience. It demonstrates how a product can own the workspace and event
surface without owning every underlying agent.

### Weak points

The inspected Agent Canvas code does not evidence Djinn's signed proposal,
revision reconciliation, or equally strong dependency-governed delivery
contract. Broad backend support increases capability variance.

### What Djinn should lean on

- Build a registry of worker backends and negotiated capabilities.
- Normalize lifecycle events across native and external agents.
- Support event-triggered and scheduled work without bypassing proposal policy.

### Where Djinn is better

Djinn owns the semantics of the work graph and contract instead of merely
hosting heterogeneous sessions.

### Where Djinn is worse

It has a much smaller integration surface and tightly couples execution to its
native worker mechanism.

Source: [OpenHands repository](https://github.com/OpenHands/OpenHands)

## 7. Continue

### Key features

- Plan, Normal, and Auto agent modes.
- Allow, Ask, and Exclude policies for tools and actions.
- Explicit AskQuestion interaction.
- Terminal UI session resume and fork.
- Background jobs and configurable models/context providers.

### Strong points

Continue separates autonomy policy from the conversational mode. That is exactly
the distinction Djinn needs: “guided” should not be a binary on/off switch for
every approval and tool.

### Weak points

Continue is an IDE/terminal agent platform, not a durable delivery orchestrator.
It has limited global graph governance, review independence, and multi-repo
proposal semantics.

### What Djinn should lean on

- Model autonomy as allow/ask/deny by action category.
- Make interaction style independent from execution permissions.
- Support session fork for alternate implementation exploration.

### Where Djinn is better

Djinn's graph, scheduling, review roles, and proposal contract are much stronger.

### Where Djinn is worse

Its current configuration has coarse provider/model controls but no clear
human-readable action policy.

Source: [Continue repository](https://github.com/continuedev/continue)

## 8. Goose

### Key features

- Interactive and headless execution.
- Plan confirmation and multiple permission modes.
- Recipes with typed parameters, response schemas, retries, and subrecipes.
- Extension/tool ecosystem.
- Agent Client Protocol implementation.
- Persistent sessions and reusable workflows.

### Strong points

Goose provides a clean bridge between interactive work and repeatable,
machine-readable automation. Recipes are particularly useful prior art for
typed inputs, expected outputs, retries, and composable work.

### Weak points

Its “smart permissions” are best-effort and the autonomous default can obscure
the boundary between recommended and authorized work. Recipes are workflows,
not a revisioned global delivery contract.

### What Djinn should lean on

- Borrow typed input/output schema and retry policy for task deliverables.
- Use ACP as one transport adapter for interactive workers.
- Keep explicit Djinn policy authoritative instead of inheriting an agent's
  smart-permission guesses.

### Where Djinn is better

Djinn has stronger contract governance, cross-repository scheduling, isolation,
and review roles.

### Where Djinn is worse

It lacks Goose's portable workflow format, extension ecosystem, and interactive
to headless continuity.

Source: [Goose repository](https://github.com/aaif-goose/goose)

## 9. OpenCode

### Key features

- Primary Build and Plan modes.
- Parallel subagents.
- Allow, Ask, and Deny permission rules.
- Automatic operation with configurable boundaries.
- Undo, resume, and persistent sessions.
- Agent Client Protocol support.

### Strong points

OpenCode provides a concise, understandable agent-control model. Parallel
subagents and permission rules are available without forcing users into a
separate orchestration product.

### Weak points

It is session- and repository-centric. It does not offer Djinn's signed
proposal, multi-repository graph, role-governed review, or runtime
reconciliation.

### What Djinn should lean on

- Adopt a compact permission vocabulary.
- Expose sub-work and session recovery directly.
- Support OpenCode through ACP when its advertised capabilities match the task.

### Where Djinn is better

Djinn owns durable delivery semantics beyond the coding session.

### Where Djinn is worse

The interactive operator experience and permission policy are far behind.

Source: [OpenCode repository](https://github.com/anomalyco/opencode)

## 10. Plandex

### Key features

- Every plan event is versioned.
- Branch, rewind, and alternate-plan workflows.
- Five autonomy levels.
- Pending-change sandbox with diff, reject, and apply controls.
- Command execution, auto-debugging, and rollback loops.
- Background tasks.
- Smart context selection and project maps.

### Strong points

Plandex has the most coherent combination of autonomy profiles, durable plan
history, safe pending changes, and iterative validation. It proves that
long-running work can remain inspectable without demanding constant approval.

### Weak points

Rewind semantics are constrained: reverting without a branch can lose later
history. Its isolation is lighter than Djinn's job model, and repository
activity was less current than several other projects at review time.

### What Djinn should lean on

- Copy the idea of named autonomy levels, but decompose them into explicit axes.
- Maintain pending versus accepted changes and visible validation evidence.
- Version operator steering events alongside task attempts.

### Where Djinn is better

Djinn has stronger distributed scheduling, Kubernetes isolation, independent
review, cross-repository governance, and proposal reconciliation.

### Where Djinn is worse

It has no comparable plan-history navigation, autonomy presets, or pending
change review loop.

Source: [Plandex repository](https://github.com/plandex-ai/plandex)

## 11. Vibe Kanban

### Key features

- Tasks and attempts can use different agents and base branches.
- Subtasks are tied to attempts.
- Live logs, follow-ups, approvals, and message replay.
- Review comments can return a task to In Progress.
- Embedded browser preview, development logs, and component selection.
- Multi-repository workspaces and multiple simultaneous sessions.

### Strong points

Vibe Kanban has the best direct prior art for a user-checkable guided mode.
The user can see the process, inspect the output, interact with a running
attempt, and send concrete review feedback without leaving the task surface.

### Weak points

The inspected task model is comparatively thin: title, description, status,
project, and parent workspace. It does not evidence a signed, versioned
acceptance contract or Djinn-style proposal reconciliation. Dependency
semantics appear weaker than Djinn's graph.

### What Djinn should lean on

- Copy live action logs, follow-up composer, replay, preview, and inline review.
- Make every guided task produce a concrete validation surface: mocked API
  response, rendered UI, command transcript, schema diff, or another appropriate
  artifact.
- Keep preview/checkability separate from final acceptance.

### Where Djinn is better

Djinn has a much stronger contract and graph model, plus explicit planning and
review roles.

### Where Djinn is worse

Vibe makes running work understandable and checkable. Djinn currently exposes a
thread but removes the user's ability to participate.

Source: [Vibe Kanban repository](https://github.com/BloopAI/vibe-kanban)

## 12. mini-SWE-agent

### Key features

- A deliberately minimal agent loop that continues until an exit condition.
- Human, confirmation, and “yolo” modes.
- Interrupt injects a user message into the trajectory.
- Finish can be confirmed or reopened as a new task.
- Trajectories persist messages, actions, cost, and status.

### Strong points

mini-SWE-agent demonstrates that steering does not require an elaborate
conversation architecture. An interrupt can simply become the next
high-priority user observation in a durable trajectory.

### Weak points

It intentionally omits most organizational orchestration: dependency graphs,
proposal governance, multi-repository scheduling, independent review, and rich
recovery.

### What Djinn should lean on

- Use an append-only attempt event stream for direction, observation, and
  agent output.
- Treat interrupt as a first-class control event with deterministic priority.
- Keep the primitive simple even if Djinn's surrounding policy is richer.

### Where Djinn is better

Almost every system-level orchestration dimension.

### Where Djinn is worse

Djinn's inability to inject a user direction into an active attempt is a
surprising gap given how little machinery the basic feature requires.

Source: [mini-SWE-agent repository](https://github.com/SWE-agent/mini-swe-agent)

## 13. GitHub Spec Kit

### Key features

- Constitution, specify, clarify, plan, checklist, tasks, analyze, implement,
  and converge stages.
- Dependency-ordered task generation.
- Workflow gates with approve, reject, retry, skip, pause, and resume behavior.
- Bounded fan-out and iterative do-while primitives.
- Persistent Markdown artifacts that remain inspectable and versionable.
- Broad agent integration and an open command/workflow ecosystem.

### Strong points

Spec Kit is the closest open-source source of reusable governance and workflow
primitives. It has a stronger explicit authoring process than Djinn and a
healthy separation between specification, planning, validation, and
implementation.

### Weak points

Its own persistence documentation says it does not enforce a persistence model.
Flow-back from implementation into specifications is manual, which permits
silent divergence. Monorepo projects are independently initialized and do not
inherit a shared constitution automatically. It is a toolkit, not a durable
runtime control plane.

### What Djinn should lean on

- Import or compile `spec.md`, `plan.md`, and `tasks.md` into Djinn proposals and
  graphs.
- Adopt reusable gate, fan-out/fan-in, and bounded-loop primitives.
- Avoid rebuilding the authoring ecosystem that Spec Kit already has.
- Preserve Djinn's runtime reconciliation as the enforcement layer Spec Kit
  intentionally does not provide.

### Where Djinn is better

Djinn enforces revision reconciliation over queued, running, and already merged
work, and it owns a durable global multi-repository graph.

### Where Djinn is worse

It has fewer composable workflow primitives, less structured clarification and
analysis, and a smaller integration ecosystem.

Sources: [Spec Kit repository](https://github.com/github/spec-kit),
[Spec persistence](https://github.com/github/spec-kit/blob/main/docs/concepts/spec-persistence.md),
[Monorepo guide](https://github.com/github/spec-kit/blob/main/docs/guides/monorepo.md)

## 14. gptme

### Key features

- Git-tracked agent memory, journal, task queue, and lessons.
- Scheduled and event-triggered run loops.
- Verifier profiles can run in isolated throwaway worktrees without edit tools.
- Durable logs and inspectable trajectories.
- Early Agent Client Protocol support.

### Strong points

gptme is unusually disciplined about durable agent memory and independent
verification. A verifier that cannot modify the candidate workspace is strong
prior art for preserving reviewer independence.

### Weak points

The documented read-only verifier restrictions are partly soft policy, and ACP
support is incomplete: tool-call reporting, permission handling, persistence,
and cancellation are still phased work. Its orchestration is less structured
than Djinn's proposal graph.

### What Djinn should lean on

- Strengthen reviewer isolation so validation cannot silently repair its own
  subject.
- Persist lessons and failure evidence at the proposal/task level.
- Use ACP only after capability negotiation; do not assume protocol presence
  means feature parity.

### Where Djinn is better

Djinn has stronger graph governance, scheduling, role state, and multi-repo
execution.

### Where Djinn is worse

Its reviewer isolation and durable learning/evidence model are less explicit.

Source: [gptme repository](https://github.com/gptme/gptme)

## 15. Gemini CLI

### Key features

- Formal editable plan approval and Plan mode.
- Experimental next-turn steering that distinguishes new tasks from contextual
  input.
- Live todo/progress presentation.
- Shadow Git plus conversation checkpointing.
- Experimental worktree isolation.
- A comparatively complete Agent Client Protocol implementation over JSON-RPC
  and stdio, including session creation/loading, prompt, cancel, modes, model
  selection, and proxied filesystem operations.

### Strong points

Gemini provides the best open-source protocol-level example for controlled
interactive sessions. Its steering classifier, plan approval, todo display,
checkpointing, and ACP implementation are all directly relevant.

### Weak points

These capabilities govern a coding session, not a signed global delivery
contract. Several advanced features remain experimental, and multi-repository
control-plane semantics are limited.

### What Djinn should lean on

- Use Gemini's ACP behavior as a primary interoperability target.
- Separate a true steering instruction from incidental user context.
- Expose live task progress as explicit todos/checkpoints.
- Require capability discovery for cancellation, modes, permissions,
  persistence, and filesystem delegation.

### Where Djinn is better

Djinn has the durable organizational graph, explicit roles, global proposal,
and runtime reconciliation Gemini lacks.

### Where Djinn is worse

It has no comparable protocol adapter, plan-approval conversation, live
steering, or checkpoint UX.

Sources: [Gemini CLI repository](https://github.com/google-gemini/gemini-cli),
[Gemini ACP mode](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/acp-mode.md)

The pinned commit hashes and exact evidence paths for all fifteen repositories
are recorded in [open-source-review.md](./open-source-review.md). The links
above favor readable project entry points; conclusions should be reproduced
from the pinned evidence before being promoted into a permanent ADR.

## Competitive groups

### Closest full product analogue

**Kilo Gas Town** is the closest on paper. Convoys, beads, polecats, refinery,
mayor, reconciliation, evidence, and gates overlap directly with Djinn's graph,
roles, workers, and review loop. The important caveat is that the orchestration
implementation was not present in the inspected open-source repository.

### Closest reusable governance toolkit

**Spec Kit** has the most useful open workflow and specification primitives.
Djinn should interoperate with it and enforce its artifacts at runtime, not
compete to recreate its authoring ecosystem.

### Best guided operator experience

**Vibe Kanban** and **Cline Kanban** show how live actions, diffs, preview,
comments, verification, and parallel work can coexist in one task surface.

### Best autonomy and recovery models

**Plandex**, **Cline**, **Gemini CLI**, and **Codex** provide the strongest prior
art for configurable autonomy, checkpointing, replay, and live intervention.

### Best provider-neutral control direction

**OpenHands** demonstrates the product value of a backend registry, while ACP
implementations in Gemini, Goose, Cline, Kilo, OpenCode, and gptme show an
emerging session interoperability layer.

## What Djinn should build, adapt, and avoid

### Build: the part only Djinn can own

1. A guided execution policy layered over the existing proposal/graph model.
2. Versioned steering events attached to task attempts.
3. Validation milestones with typed evidence and explicit human disposition.
4. Reconciliation rules that distinguish:
   - implementation guidance,
   - deliverable or acceptance changes,
   - proposal-scope changes.
5. Capability-aware scheduling and fallback policy.
6. An operator view combining graph state, live attempt activity, validation
   evidence, decisions, and next control actions.

### Adapt: proven external patterns

1. **ACP plus native adapters** for external agent sessions.
2. **Codex app-server integration** for Codex-specific richer capabilities.
3. **Spec Kit import/export** for specification, planning, and task artifacts.
4. **Vibe/Cline Kanban interaction design** for live logs, diffs, comments, and
   previews.
5. **Plandex autonomy profiles**, decomposed into explicit policy axes.
6. **Spec Kit workflow primitives** for gates, bounded loops, fan-out, and
   fan-in.
7. **gptme/Kilo reviewer isolation** and evidence requirements.
8. **Aider's test/lint feedback loop** for rapid, visible verification.
9. **Cline/Gemini checkpoint concepts** as execution recovery points.

### Avoid: attractive mistakes

1. Do not replace Djinn's control plane with ACP. ACP is a session transport,
   not a proposal contract, dependency scheduler, or reconciliation engine.
2. Do not make “guided” mean “ask before every tool.” Interaction cadence and
   permission policy are separate axes.
3. Do not silently edit signed acceptance criteria from a steering message.
4. Do not equate a checkpoint with a validation milestone. One is recovery; the
   other is evidence and a decision gate.
5. Do not build another generic IDE chat surface. Djinn's advantage is
   coordinated delivery, not model conversation.
6. Do not trust a common protocol name as proof of common capabilities. Current
   ACP implementations differ materially.

## Recommended worker architecture

```text
Djinn proposal / revision / signoff
                |
                v
      coordinator graph + reconciliation
                |
                v
        WorkerSessionDriver
          |       |        |
          |       |        +-- Codex app-server adapter
          |       +----------- ACP adapter
          +------------------- native Djinn adapter
                |
                v
  normalized events + negotiated capabilities
```

The driver should expose capabilities rather than pretend all agents behave the
same:

- `stream_events`
- `send_direction`
- `queue_direction`
- `interrupt`
- `pause_resume`
- `cancel`
- `request_approval`
- `report_tool_calls`
- `checkpoint_restore`
- `fork_session`
- `structured_result`
- `filesystem_proxy`

Scheduling policy can then select an adapter that satisfies the task's required
capabilities or fall back explicitly. A task that requires a user validation
milestone must not be assigned to a driver that cannot pause, surface evidence,
and resume deterministically.

## Direct verdict

The proposal still makes sense, but the differentiator needs sharper language:

> Djinn is a durable, governed delivery control plane that can run autonomously
> or let humans steer and validate work at explicit boundaries without losing
> the signed contract.

That is stronger than “a kanban for coding agents” and more defensible than “an
autonomous loop.” Competitors already have chat, worktrees, checkpoints,
multi-agent execution, reviews, and boards. Djinn's moat is the combination of
contract governance, graph-wide reconciliation, multi-repository execution,
and optional human control over the same durable run.
