# Guided execution — competitive review

Date: 2026-07-29. Status: provisional; owner validation pending.

## Verdict

Proceed, but not with the original two-axis model.

The valuable idea is not “give Djinn a chat box.” That capability is already
table stakes. The valuable idea is to make human input and validation durable,
audited events in Djinn's governed execution graph while preserving the
autonomous default.

Keep:

- safe-boundary steering;
- a stable deliverable contract and mutable sailing plan;
- effective policy snapshot on each task;
- user-checkable proof.

Change:

- separate execution profile, message intent, and validation policy;
- call checkable proof a validation milestone, not a checkpoint;
- use a typed evidence envelope with incremental adapters;
- make guided mode pace dispatch, not merely expose a composer;
- route current maneuvers, follow-up work, and contract changes differently.

## Competitive matrix

| Product | Durable work unit | Human control while running | Validation | Orchestration center |
|---|---|---|---|---|
| Claude Code | conversation/session | redirect or interrupt; switch permission/plan modes | live preview, endpoint checks, diff, undo checkpoints | human-driven coding session |
| Codex | thread/turn | steer current turn, enqueue future input, interrupt | diff/review/tests/worktrees | session-centric local/cloud agent |
| Cursor | chat/background-agent session | steer, queue, interrupt, follow up, take over | todos, diffs, terminals/environment | IDE/session-centric parallel agents |
| GitHub Copilot | issue/session/PR | Interactive, Plan, or Autopilot; steer after tool call; queue/stop | logs, diff, tests, PR review | GitHub issue-to-PR workflow |
| Devin | session/PR plus managed child sessions | message, pause, stop, limit, and coordinate children | worklog, plan, PR/review | coordinator over parallel isolated agents |
| Djinn today | signed proposal and multi-project dependency graph | proposal revision/reconciliation; no active task steering | acceptance criteria, AI reviewer, rejection loop, PR | governed graph over isolated replaceable workers |

## Key difference

Djinn is a software-delivery control plane, not primarily an agent session
product.

Its durable contract is the versioned proposal and the execution graph produced
from it. The graph spans projects, dependencies, roles, attempts, reviewers, and
reconciliation when the proposal changes. Agent sessions are replaceable
workers inside that contract.

Most competitors make the session, issue, or pull request the durable center and
leave more orchestration judgment with the human. Devin and Copilot are closing
that gap, so “parallel autonomous agents plus steering” is not a moat.

The defensible extension is:

> graph-linked steering and validation provenance that survives worker,
> session, and model boundaries without silently changing the signed contract.

## Godfly challenges

### High — guided mode without pacing is fake

- **Assumption:** A live composer makes execution steerable.
- **Evidence:** Djinn can dispatch several ready tasks concurrently under model
  and lane capacity limits (E-014).
- **Alternative:** Guided builds use a small active-task budget and optional
  validation holds between dependency waves (D-007).
- **Validation test:** Run the same multi-task build at normal capacity and at
  one active task; measure how often user feedback arrives before dependent work
  makes it stale.

### High — interaction, autonomy, and approval are not one setting

- **Assumption:** `autonomous` versus `guided` fully specifies runtime behavior.
- **Evidence:** Competitors independently model session autonomy and
  steer/queue/interrupt delivery (E-009, E-010).
- **Alternative:** Three typed contracts with named presets (D-005).
- **Validation test:** Write state tables for late steer, queued follow-up,
  required approval, and guided publish-and-continue. If one enum needs
  exceptions, the single-mode model fails.

### High — untyped scope changes can bypass proposal governance

- **Assumption:** Every human message belongs in the active worker context.
- **Evidence:** Djinn already reconciles proposal revisions against the
  graduated graph (E-001, E-013).
- **Alternative:** Explicitly route maneuver, follow-up, and contract change
  intents (D-008).
- **Validation test:** Feed ten realistic corrections to a classifier and have
  the owner label which may alter acceptance criteria. Any silent disagreement
  is a contract-integrity defect.

### Medium — “check every task” can create proof theater

- **Assumption:** Every task can expose a meaningful runnable preview.
- **Evidence:** UI/API work can; internal refactors and dependency plumbing may
  only produce automated evidence. Generic dummy output proves nothing (E-008,
  E-011).
- **Alternative:** Require a validation milestone or an explicit
  automated-evidence-only justification (D-006).
- **Validation test:** Apply the schema to one API, UI, refactor, migration, and
  infrastructure task. Reject evidence that does not help a user decide whether
  to continue.

## Recommended first spike

Use one API vertical slice:

1. Guided build defaults to one active implementation task.
2. Planner emits a contract-backed HTTP validation milestone.
3. Task UI shows sailing plan, evidence, and three explicit controls: steer,
   enqueue, stop.
4. A steer targets the expected task attempt/session/turn and is applied only at
   the next safe reply-loop boundary.
5. A late steer falls back to the queue visibly.
6. Acceptance-criteria changes are rejected from steering and routed to proposal
   revision/reconciliation.
7. Compare completion time, stale-feedback rate, rework, and reviewer rejection
   rate against the autonomous path.

## Primary sources

- [GitHub Copilot app agent sessions](https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions)
- [GitHub Copilot SDK steering and queueing](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/steering-and-queueing)
- [Cursor 1.4 steering and queueing](https://cursor.com/changelog/1-4)
- [Claude Code permission modes](https://code.claude.com/docs/en/permission-modes)
- [Claude desktop preview and verification](https://code.claude.com/docs/en/desktop)
- [Devin advanced capabilities](https://docs.devin.ai/work-with-devin/advanced-capabilities)
