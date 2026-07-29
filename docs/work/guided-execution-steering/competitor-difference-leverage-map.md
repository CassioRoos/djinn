# Competitor Difference and Leverage Map

Date: 2026-07-29

This document answers a narrower question than the feature deep dive:

> What is each repository fundamentally optimizing, how does that differ from
> the others, and how should Djinn exploit the difference?

The useful distinction is not which product has chat, plans, worktrees, or
review. Nearly all of them have some version of those features. The useful
distinction is the product's **durable unit**, **control locus**, **trust
boundary**, and **extension surface**.

## One thing to remember about each repository

| Repository | Durable unit | Control locus | Key difference from the others | Best Djinn leverage |
|---|---|---|---|---|
| **Codex** | thread, turn, goal | interactive agent runtime | Richest combined steer/pause/subagent/worktree execution surface | Native app-server adapter and interaction semantics |
| **Aider** | conversation plus Git commits | local pair-programming loop | Smallest, fastest edit-lint-test-diff-undo loop | Embed its validation rhythm inside every Djinn attempt |
| **Cline** | persistent task/session | IDE agent with approvals | Recovery-first interaction through shadow-Git checkpoints | Adapt split workspace/conversation recovery |
| **Cline Kanban** | card plus worktree | dependency-aware board | Card dependencies automatically drive isolated agent work | Adapt graph visualization, scoped diffs, and inline feedback |
| **Kilo Gas Town** | bead/convoy in a town | role-based orchestration product | Closest full analogue to Djinn's graph, workers, review, and reconciliation | Competitive specification; do not treat docs as reusable code |
| **OpenHands** | conversation/automation | provider-neutral control center | Broadest backend registry across local, VM, cloud, and external agents | Adapt backend registration and normalized lifecycle events |
| **Continue** | session | IDE/TUI agent policy | Cleanest separation of Plan/Normal/Auto from Allow/Ask/Exclude | Adapt permission schema independently from guided mode |
| **Goose** | session or recipe | extensible runtime plus workflow recipe | Best typed reusable automation bridge between chat and headless runs | Import recipe concepts; use ACP driver where capabilities fit |
| **OpenCode** | session with subagents | compact terminal agent | Minimal, legible Build/Plan plus parallel-subagent model | ACP integration and simple permission vocabulary |
| **Plandex** | versioned plan | plan-history and pending-change engine | Strongest plan branching, autonomy levels, and unapplied-change review | Adapt autonomy presets and event/version navigation |
| **Vibe Kanban** | task attempt/workspace | operator task board | Strongest live validation UX: logs, follow-ups, preview, diff review | Adapt the guided task cockpit |
| **mini-SWE-agent** | trajectory | minimal loop-until-exit kernel | Proves steering and durable trajectories need very little machinery | Use as a reference model for attempt event semantics |
| **Spec Kit** | specification artifact set and workflow | artifact compiler/harness | Strongest open spec-to-plan-to-task and workflow primitive ecosystem | Compile/import artifacts into Djinn's governed runtime |
| **gptme** | persistent agent workspace and memory | long-lived autonomous agent | Strongest Git-tracked memory, lessons, schedules, and isolated verifier idea | Adapt verifier isolation and durable learning evidence |
| **Gemini CLI** | session, plan, and todos | interactive agent plus protocol server | Most complete inspected ACP example and explicit steering classification | Primary ACP conformance target and routing prior art |
| **Djinn** | signed proposal plus reconciled multi-project graph | durable delivery control plane | Contract survives individual sessions, workers, reviews, and revisions | Keep this layer authoritative; make every external capability subordinate to it |

## The five product archetypes

### 1. Session-first coding agents

Products: Codex, Aider, Cline, Continue, OpenCode, and Gemini CLI.

Their system of record is the active conversation or task session. Plans,
todos, subagents, checkpoints, and permissions improve that session.

They differ from one another in what they optimize:

- **Codex:** breadth of interactive and long-running execution.
- **Aider:** shortest code-feedback loop.
- **Cline:** checkpoint recovery and IDE task continuity.
- **Continue:** transparent permissions and modes.
- **OpenCode:** compact parallel-agent terminal workflow.
- **Gemini:** formal planning, steering classification, and protocol
  interoperability.

#### How Djinn should leverage them

Treat them as **replaceable execution engines**, not as the owner of the work.
The proposal, task contract, dependency state, steering provenance, and
validation disposition remain in Djinn. A worker driver opens or resumes a
session, forwards bounded work, consumes normalized events, and closes the
attempt.

This is where ACP and the Codex app-server belong.

#### What Djinn must not copy

Do not turn the transcript or agent todo list into the durable work graph.
Those structures are optimized for one context window and one agent runtime.

### 2. Agent boards and control centers

Products: Cline Kanban, Vibe Kanban, and OpenHands.

Their defining capability is not a smarter coding loop. It is making multiple
agent sessions visible and operable:

- **Cline Kanban:** dependencies and worktree-backed cards.
- **Vibe Kanban:** task attempts, live feedback, preview, and code review.
- **OpenHands:** heterogeneous backends, automation triggers, and environment
  choice.

#### How Djinn should leverage them

Adapt their **operator experience**:

- graph plus current wave;
- active attempt and last meaningful action;
- cumulative and task-scoped diff;
- live processes and preview;
- validation artifact;
- inline steering and reviewer comments;
- pause, resume, retry, replace, and escalate controls.

OpenHands also supplies prior art for a backend registry. Vibe and Cline Kanban
supply the interaction design.

#### What Djinn must not copy

Do not make a manually edited board the source of truth. Djinn's board should
be a projection of the governed proposal graph and runtime state.

### 3. Specification and workflow systems

Products: Spec Kit, Goose, and Plandex.

All three persist more structure than a chat, but they persist different kinds
of structure:

- **Spec Kit:** inspectable specification, plan, task, and workflow artifacts.
- **Goose:** reusable parameterized recipes with schemas and retries.
- **Plandex:** versioned plan events, branches, autonomy levels, and pending
  changes.

#### How Djinn should leverage them

Use three different integration mechanisms:

1. **Spec Kit:** artifact import/export or a compiler into Djinn proposals,
   epics, tasks, dependencies, and validation milestones.
2. **Goose:** recipe-inspired typed task inputs, outputs, retries, and nested
   operations; optionally execute Goose through ACP.
3. **Plandex:** versioned operator-event history and autonomy presets.

#### What Djinn must not copy

Do not confuse build-time artifacts with runtime enforcement. Spec Kit
deliberately leaves persistence and flow-back choices to teams; Goose recipes
are reusable executions; Plandex plans are versioned agent workspaces. None
should replace Djinn's proposal revision and reconciliation contract.

### 4. Autonomous-agent kernels

Products: mini-SWE-agent and gptme.

They occupy opposite ends of the same axis:

- **mini-SWE-agent:** the smallest useful loop and trajectory.
- **gptme:** a persistent agent with Git-tracked memory, tasks, lessons, and
  schedules.

#### How Djinn should leverage them

- Use mini-SWE-agent to keep the worker-attempt protocol small: observations,
  actions, results, steering input, costs, and terminal status.
- Use gptme's verifier pattern to harden independent review and its
  memory/lesson pattern for proposal-scoped learning.

#### What Djinn must not copy

Do not create a permanent agent personality that becomes the hidden owner of
project truth. Djinn workers must remain disposable; learning must be explicit,
scoped, reviewable, and portable to a replacement worker.

### 5. Full orchestration analogue

Product: Kilo Gas Town.

Gas Town is different because it spans nearly the entire stack: durable work
items, dependency convoys, multiple repository rigs, isolated workers,
coordination, reconciliation, independent review, retries, and escalation.

#### How Djinn should leverage it

Use it as a **competitive acceptance test**:

- Can Djinn show the complete graph and current staged convoy?
- Can every worker be inspected, redirected, replaced, or escalated?
- Is independent review enforced?
- Does every completion carry checkable evidence?
- Can the user understand why the reconciler took an action?

#### What Djinn must not copy

The inspected Kilo repository contains Gas Town documentation and assets, not
the platform implementation. Depending on it as open-source infrastructure
would be wishful thinking. Also, Djinn should preserve its stronger signed
proposal and global revision-reconciliation model rather than merely renaming
tasks as beads and graphs as convoys.

## The actual strategic differences

### Difference 1: What survives the agent session?

| Survival model | Products | Implication |
|---|---|---|
| Conversation/session | Codex, Aider, Cline, Continue, OpenCode, Gemini | Excellent interaction; weaker organization-wide contract |
| Card/task attempt | Cline Kanban, Vibe | Better operational visibility; graph governance varies |
| Plan/spec/workflow | Spec Kit, Goose, Plandex | Better reproducibility and authoring; runtime enforcement varies |
| Persistent agent memory | gptme | Strong continuity; risk of hidden or personality-bound state |
| Trajectory only | mini-SWE-agent | Simple and auditable; little organizational structure |
| Orchestration graph | Kilo Gas Town | Broad control plane; open implementation not evidenced |
| Signed proposal and reconciled graph | Djinn | Strong governance; poor live interaction today |

**Djinn leverage:** allow external sessions to die without losing intent,
evidence, decisions, or recovery state. Session durability is useful; proposal
durability remains authoritative.

### Difference 2: Who decomposes and coordinates work?

- Parent-agent delegation: Codex, Kilo agent modes, OpenCode.
- Human-visible board: Cline Kanban, Vibe.
- Artifact/workflow compiler: Spec Kit, Goose.
- Versioned planning runtime: Plandex.
- Central durable coordinator: Djinn and documented Gas Town.

**Djinn leverage:** accept decomposition proposals from agents or Spec Kit, but
compile them into a coordinator-owned graph. Agents may recommend graph
changes; they do not directly rewrite signed scope.

### Difference 3: How does the human exert control?

- Conversational steering: Codex, Aider, Cline, Gemini.
- Permission approval: Continue, Goose, OpenCode, Codex.
- Board/review feedback: Vibe and Cline Kanban.
- Workflow gates: Spec Kit and Gas Town.
- Autonomy presets: Plandex.

These are not equivalent controls.

**Djinn leverage:** expose them as independent policy axes:

1. execution profile;
2. message intent;
3. action permission;
4. validation gate;
5. dispatch pacing.

A “guided” preset can configure all five without collapsing them into one
irreversible mode enum.

### Difference 4: What counts as proof?

- Self-check or command output: most session agents.
- Automatic lint/test feedback: Aider.
- Diff and runnable preview: Vibe and Cline Kanban.
- Pending-change review and auto-debug rollback: Plandex.
- Independent verifier/reviewer: gptme, Gas Town, and Djinn.
- Typed schema or workflow outcome: Goose and Spec Kit.

**Djinn leverage:** combine these into a validation milestone:

```text
claim
  + artifact reference
  + reproduction action
  + expected observation
  + machine result
  + reviewer identity
  + human disposition when required
```

No competitor's single proof mechanism covers every task class. Djinn can make
the evidence envelope stable while adapters handle HTTP, preview, CLI, query,
plan, migration, test, and custom evidence.

### Difference 5: How is failure recovered?

- Undo/commit reversal: Aider.
- Workspace and conversation checkpoint: Cline and Gemini.
- Plan branch/rewind: Plandex.
- Session resume/fork: Continue, Codex, OpenCode.
- Retry/review/rework: Goose, Vibe, Gas Town, Djinn.
- Graph reconciliation after contract revision: Djinn.

**Djinn leverage:** preserve all four layers instead of calling them all
“checkpoint”:

1. workspace snapshot;
2. session resume point;
3. task-attempt retry/replacement;
4. proposal-graph reconciliation.

### Difference 6: Where is the isolation boundary?

- Current repository/process: Aider and lightweight agents.
- Shadow Git/checkpoint repository: Cline and Gemini.
- Git worktree: Cline Kanban, Vibe, Codex, gptme verifier.
- Container/VM/cloud backend: OpenHands.
- Kubernetes job: Djinn.

**Djinn leverage:** retain Kubernetes isolation for durable delivery while
allowing worker drivers to use their own internal worktree/checkpoint mechanism.
The adapter must report what is recoverable and what is merely local to that
agent.

### Difference 7: How can Djinn connect?

| Connection type | Best targets | Use |
|---|---|---|
| Protocol | Gemini, Goose, Cline, Kilo, OpenCode, gptme, OpenHands | ACP worker sessions with negotiated capabilities |
| Native structured API | Codex | App-server adapter for richer Codex behavior |
| Artifact interchange | Spec Kit, Goose | Import specifications, plans, tasks, recipes, and result schemas |
| UX/pattern adaptation | Vibe, Cline Kanban, Plandex, Continue | Operator cockpit, history, permissions, autonomy presets |
| Internal algorithm/reference | Aider, mini-SWE-agent, gptme | Feedback loop, trajectory, isolated verifier |
| Competitive acceptance suite | Kilo Gas Town | Ensure Djinn's orchestration experience stays ahead |

Protocol support is not capability equivalence. Every adapter must declare and
prove its operations through executable conformance tests.

## The leverage stack Djinn should own

```text
┌───────────────────────────────────────────────────────────────┐
│ Operator cockpit                                             │
│ Vibe/Cline Kanban UX + Plandex history + Continue permissions│
├───────────────────────────────────────────────────────────────┤
│ Guided control                                               │
│ steer/queue/interrupt + validation gates + dispatch pacing   │
├───────────────────────────────────────────────────────────────┤
│ Djinn contract and runtime                                   │
│ signed proposal + graph + reconciliation + review provenance │
├───────────────────────────────────────────────────────────────┤
│ Worker-session drivers                                       │
│ native Djinn + ACP + Codex app-server                        │
├───────────────────────────────────────────────────────────────┤
│ Execution engines                                            │
│ Codex/Gemini/Cline/Goose/OpenCode/etc.                       │
├───────────────────────────────────────────────────────────────┤
│ Evidence and recovery                                        │
│ Aider loop + Vibe preview + gptme verifier + Cline snapshots │
└───────────────────────────────────────────────────────────────┘
```

Spec Kit sits alongside the top of this stack as an authoring/import surface.
It feeds the Djinn contract; it does not sit beneath the scheduler as an agent.

## Prioritized exploitation plan

### 1. Make the native Djinn attempt interactive

Add durable steer, enqueue, and interrupt events at safe reply-loop boundaries.
This validates the product contract before external-agent variance is added.

**Leverages:** Codex, Gemini, mini-SWE-agent.

### 2. Add the validation milestone envelope

Start with HTTP/mock, command/test, diff, and preview adapters. A guided task
must produce something the operator can check without reading a transcript.

**Leverages:** Aider, Vibe, Cline Kanban, Goose, gptme.

### 3. Build the operator cockpit

Show graph position, current action, live logs, scoped diff, evidence, pending
directions, validation decision, and the next dependency wave.

**Leverages:** Vibe, Cline Kanban, Plandex.

### 4. Separate policy axes and ship two presets

Persist execution, message, permission, validation, and pacing policy
independently. Initially expose friendly Autonomous and Guided presets.

**Leverages:** Continue, Goose, Plandex, Codex.

### 5. Introduce `WorkerSessionDriver`

Keep the native driver, then add:

1. an ACP adapter tested first against Gemini;
2. a Codex app-server adapter;
3. additional ACP agents only after conformance testing.

**Leverages:** Gemini, Codex, OpenHands, Goose, OpenCode, Cline, Kilo, gptme.

### 6. Add Spec Kit interchange

Import specifications, plans, tasks, dependencies, and verification notes into
a proposal revision draft. Export reconciled decisions and delivery evidence
back to artifacts without silent mutation.

**Leverages:** Spec Kit.

### 7. Harden independent verification and recovery

Run reviewers in a non-editing environment, persist the evidence they judged,
and distinguish workspace restore, session resume, attempt replacement, and
graph reconciliation.

**Leverages:** gptme, Gas Town, Cline, Gemini, Plandex.

## Direct strategic verdict

Djinn should not try to beat every repository at its specialty:

- It will not be a better terminal pair programmer than Aider.
- It will not have a larger IDE ecosystem than Continue or Cline.
- It will not out-author Spec Kit's open specification ecosystem quickly.
- It should not maintain fifteen custom agent runtimes.

Djinn wins by **composing their specialties under a stronger contract**:

> Let developers author with Spec Kit, execute with Codex/Gemini/other agents,
> inspect through a Vibe-quality cockpit, validate with Aider-fast feedback and
> gptme-style independent review, and recover with Cline/Plandex-grade history—
> while Djinn remains the authority for signed scope, dependencies, revision
> reconciliation, and delivery provenance.

That is leverage rather than imitation.

Pinned revisions and exact source paths are in
[open-source-review.md](./open-source-review.md). Full per-repository features,
strengths, and weaknesses are in
[open-source-deep-dive.md](./open-source-deep-dive.md).
