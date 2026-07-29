# Spec: Guided Execution Cockpit

## Status

Proposed for a native-driver vertical slice. This document turns the research in
this toolshed into an implementable feature boundary; it does not accept the
remaining product decisions in `decisions.md` on the owner's behalf.

## Verdict

Djinn can add the requested interaction without weakening its autonomous
workflow. The right feature is a **Guided Execution Cockpit**, not a generic
chat box:

1. show the task's meaningful live execution state;
2. accept durable human course corrections and apply them at a safe turn
   boundary;
3. publish runnable, task-specific validation milestones;
4. consolidate review, CI, attempt, and runtime evidence;
5. pace guided work so a person has time to inspect and react.

Most of the read path already exists. The missing pieces are a durable steering
ledger, an atomic reply-loop delivery seam, typed validation artifacts,
authenticated task-scoped event delivery, and guided dispatch policy.

## Problem

Djinn's proposal and graph layers are governed and collaborative, but active task
execution is effectively observation-only:

- `TaskSessionPage` renders metadata and a transcript without a composer.
- `SessionThread` deliberately drops user messages.
- `task_timeline` already combines durable session messages and activity, but
  the page does not present attempts, validation, reviews, or runtime state as
  one operational view.
- `lifecycle.step` is dispatched into the UI event store but has no consumer.
- `task_comment_add` writes a visible activity comment; ordinary user comments
  are deliberately excluded from worker feedback and therefore cannot be
  treated as steering.
- the native reply loop has a safe boundary before each provider call, but no
  durable human-input claim is performed there.

The UX gap is therefore real, but calling it "chat" understates it. A composer
without delivery state, validation, dispatch pacing, authorization, and recovery
would be observational theater.

## Goals

- Preserve today's autonomous, queue-and-finish workflow as the default.
- Add an optional guided execution profile.
- Let an authorized person steer an exact active native worker without
  corrupting an in-flight provider or tool operation.
- Make delivery visible: waiting, applied, queued, rejected, or superseded.
- Make every guided task inspectable through at least one validation milestone
  or an explicit automated-evidence-only exception.
- Put activity, validation, review, and run/backend state in one task surface.
- Make guided behavior reproducible through a resolved policy snapshot.
- Preserve and visibly re-queue unapplied guidance across worker crashes; never
  silently re-target it to a replacement attempt.
- Recover correctly across reconnects, duplicate submissions, compaction, and
  task-completion races.

## Non-goals

- Replacing the existing autonomous mode.
- Arbitrary mid-command mutation or transactional cancellation of side effects.
- Rewriting signed proposal scope or task acceptance criteria from a steering
  message.
- Generic live port forwarding from Kubernetes workers in v1.
- Switching agent/runtime backend in the middle of an attempt.
- Shipping ACP or Codex app-server drivers in the first native slice.
- Building a universal artifact store or preview system before one real
  validation adapter proves the envelope.
- Exposing chain-of-thought. The cockpit shows actions, tool state, outputs, and
  concise agent summaries; internal reasoning remains collapsed or omitted.

## Current State And Reuse Map

| Need | Existing Djinn seam | Decision |
|---|---|---|
| Durable history | `task_timeline`, session messages, activity log | Extend; do not create a second transcript |
| Live output | `session.message` SSE deltas and full messages | Reuse behind a safer task-scoped stream |
| Setup progress | `lifecycle.step` and runtime `StageStep` | Surface in the cockpit; currently dropped by UI consumers |
| Stop | `execution_kill_task` and runtime cancellation | Reuse, but add audit and explicit confirmation state |
| Safe steering | reply-loop head before the next provider stream | Add atomic direction claim and transcript append here |
| Comments | `task_comment_add` | Keep as discussion only; never silently reinterpret as steering |
| Recovery directive | task-arbitration directive | Do not reuse; it is one-shot, failure-cycle state |
| Review and CI | `TaskDetailPanel` review cycles and `CiStatusSection` | Extract/reuse components in cockpit Review tab |
| Runtime lifecycle | `SessionRuntime`, task runs, attempts, sessions | Expose capability/health data; no v1 backend switching |
| External agent support | proposed `WorkerSessionDriver` | Later adapter boundary, after native contract is proven |

## User Model

The UI may offer two simple presets, while persistence keeps the concerns
separate:

```text
Execution profile: autonomous | guided
Validation policy: final_only | publish_continue | approval_required
Message intent:    steer | enqueue | interrupt
```

- **Autonomous** means no human attention is expected. It remains steerable and
  stoppable by an authorized operator, but does not alter decomposition or
  dispatch pacing.
- **Guided** means smaller inspectable slices, a visible live cockpit, at least
  one validation milestone, and a configurable active-task budget.
- **Steer** changes the current maneuver, not the deliverable contract.
- **Enqueue** records follow-up context for a later attempt/task.
- **Interrupt** uses the existing cancellation path. It is not a fake
  high-priority chat message.

The initial product preset should be:

```text
Guided:
  execution_profile = guided
  validation_policy = publish_continue
  active_implementation_tasks = 1
```

`approval_required` is a separate opt-in; guided must not mean "stop after every
step."

## Experience

### Page layout

Keep the task contract sidebar. Replace the single transcript pane with:

```text
┌ Task contract ┐ ┌ Live execution feed + direction composer ┐ ┌ Inspector ┐
│ outcome       │ │ setup stage / active action              │ │ Validate  │
│ acceptance    │ │ agent summaries and bounded tool output  │ │ Review    │
│ constraints   │ │ human directions + delivery receipts     │ │ Run       │
│ non-goals     │ │ [Steer current run...] [Send] [Stop]     │ │ History   │
└───────────────┘ └───────────────────────────────────────────┘ └───────────┘
```

On narrower screens, the inspector becomes tabs below the live feed.

### Live execution feed

Default to signal, not exhaust:

- setup/current stage (`workspace_attach`, `context_build`, first turn);
- concise agent messages;
- tool name, state, duration, and bounded output with expand/copy;
- explicitly provenanced human directions and their delivery status;
- validation publication and disposition;
- review/CI transitions;
- attempt/session replacement, failure, retry, and completion.

Raw provider events and full logs remain expandable. Reconnect performs a
durable, cursor-based `task_cockpit` hydration; SSE is an acceleration channel,
never the source of truth.

### Direction composer

The first slice exposes one primary action, **Steer current run**, plus the
existing Stop action.

When sent, the UI immediately renders a durable receipt:

```text
Waiting for a safe boundary...
Applied before worker turn 7
Queued: choose whether to re-target the replacement attempt
Not applied: task finished
Rejected: you do not have permission
```

The client sends its observed session id to detect stale UI, and the server
resolves and persists the authoritative task run, attempt, session, and turn.
The client never supplies actor identity or role.

### Validation

The Validate tab renders typed milestones and makes their evidence executable or
directly inspectable. The first adapter is `http_fixture`.

Example API-v0 milestone:

```json
{
  "kind": "http_fixture",
  "title": "Create customer v0 contract",
  "instructions": "Submit the valid and duplicate-email examples.",
  "artifact_ref": {
    "contract_type": "openapi",
    "operation_id": "createCustomer",
    "revision": "sha256:..."
  },
  "expected": {
    "cases": [
      {
        "name": "valid",
        "request": {"method": "POST", "path": "/customers", "body": {"email": "a@example.com"}},
        "response": {"status": 201, "body": {"id": "cus_fixture_1", "email": "a@example.com"}}
      },
      {
        "name": "duplicate",
        "request": {"method": "POST", "path": "/customers", "body": {"email": "taken@example.com"}},
        "response": {"status": 409, "body": {"code": "email_taken"}}
      }
    ]
  },
  "gate": "publish_continue"
}
```

The fixture runner is authenticated, deterministic, size-bounded, and tied to an
immutable contract revision. Invented JSON without a contract or deterministic
fixture is labelled sample output and does not satisfy the milestone.

### Review

The Review tab reuses the existing CI and PR-review representations:

- current CI verdict and failing jobs;
- review cycles and inline comments;
- accepted/rejected status;
- diff/PR link;
- rework attempt and reviewer identity.

This is consolidation, not a second review state machine.

### Run/backend management

The Run tab exposes what Djinn actually controls:

- runtime kind and health;
- task run, attempt, and session identifiers;
- current stage and elapsed time;
- agent role, provider/model, tokens, cost basis;
- branch/ref and safe workspace identity;
- retry/replacement history;
- stop now, and later retry with another supported driver.

V1 does **not** promise mid-run model/backend switching. `SessionRuntime` is an
infrastructure lifecycle abstraction; agent-session interoperability belongs to
the later `WorkerSessionDriver` contract.

## Architecture

```mermaid
flowchart LR
    UI[Guided Execution Cockpit]
    MCP[Authenticated MCP mutation]
    DIR[(execution_directions)]
    LOOP[Native reply loop safe boundary]
    MSG[(session_messages)]
    VAL[(validation_milestones)]
    STREAM[Authenticated task event stream]

    UI -->|send direction + idempotency key| MCP
    MCP -->|resolve actor and active target| DIR
    DIR -->|claim oldest eligible direction| LOOP
    LOOP -->|one DB transaction: append user message + mark applied| MSG
    LOOP -->|continue next provider turn| LOOP
    DIR --> STREAM
    MSG --> STREAM
    VAL --> STREAM
    STREAM --> UI
```

The database is the source of truth. A downstream runtime frame may later wake a
worker faster, but an ephemeral frame must never be the only copy of a human
direction.

## Data Model

### Resolved execution policy

Persist the effective policy as an immutable JSON snapshot on the task run (or a
normalized companion row) when dispatch begins:

```text
execution_profile
validation_policy
guided_active_task_limit
policy_source
policy_schema_version
resolved_at
```

Resolution order for the first slice:

```text
task override > proposal/build override > project default > system default
```

Changes affect future runs unless an explicit active-run transition is recorded.

### `execution_directions`

```text
id                    UUIDv7 primary key
task_id               FK tasks
task_run_id           FK task_runs, nullable until authoritative resolution
task_attempt_id       FK task_attempts, nullable when no active attempt exists
session_id            FK sessions, nullable when queued
expected_session_id   stale-client guard supplied by client, required for steer
expected_turn         stale-turn guard, nullable
intent                steer | enqueue
body                  bounded text
classification        local_context | follow_up | possible_contract_change
classification_confidence
status                pending | applied | queued | rejected | superseded
status_reason
created_by_user_id    server-derived FK users
idempotency_key       caller-stable unique key scoped to actor
created_at
applied_at
applied_before_turn
```

Constraints:

- one actor/idempotency key produces one row;
- `steer` is accepted only for a non-terminal task;
- a pending steer targets the active implementation session, not a reviewer;
- a possible contract change is never auto-applied as scope mutation;
- body and metadata are size bounded and scrubbed from secrets before
  telemetry;
- terminal transitions are monotonic.

State behavior:

```text
active eligible session: pending -> applied
session replaced:        pending -> queued (explicit re-target required)
task becomes terminal:   pending -> rejected(reason=task_finished)
contract mutation:       pending -> queued(reason=confirmation_required)
duplicate request:       return existing row
```

### `validation_milestones`

```text
id                    UUIDv7 primary key
task_id               FK tasks
task_run_id           FK task_runs
task_attempt_id       FK task_attempts
session_id            FK sessions
kind                  http_fixture | command | test_report | diff | preview_url | custom
title
instructions
artifact_ref          validated JSON
expected              validated JSON
observed              validated JSON, nullable
gate                  final_only | publish_continue | approval_required
status                published | passed | failed | accepted | rejected | expired
published_at
disposition_by_user_id
disposition_at
schema_version
```

Small JSON/text evidence may be stored inline with strict size limits. Large or
binary evidence requires a future immutable artifact reference; arbitrary
worker filesystem paths are never browser-visible artifact references.

## API And Event Changes

### Mutations

Add typed control-plane tools:

```text
execution_direction_send(task_id, body, intent, idempotency_key,
                         expected_session_id?)
validation_milestone_disposition(milestone_id, disposition, note?,
                                 idempotency_key)
```

Worker-only publication uses an internal service/RPC capability:

```text
validation_milestone_publish(task_id, session_id, payload)
```

`execution_direction_send`:

1. resolves the authenticated actor server-side;
2. authorizes against the task;
3. reads the active task run/attempt/session;
4. rejects terminal or reviewer-targeted steering;
5. inserts idempotently;
6. emits a task-scoped event;
7. returns the authoritative target and status.

Do not extend `task_comment_add` with a magic actor role. That endpoint currently
trusts client-supplied actor fields and has different worker-consumption
semantics.

### Reads

Add a composed, cursor-based `task_cockpit` read with:

- task runs and task attempts;
- effective execution policy;
- directions and delivery receipts;
- validation milestones and dispositions;
- current lifecycle step;
- runtime capability/health summary;
- existing messages, activity, CI, and review data.

Return a summary window first, then page older messages/activity by a stable
cursor. Today's `task_timeline` loads all task sessions/messages and exhausts
all memory-event pages; extending that unbounded response would turn long-lived
guided work into a scaling bug. One paged composed read is preferable to either
that unbounded call or a UI fan-out of loosely synchronized calls.

### Events and authorization prerequisite

The current global `/events` route subscribes every connection to the broadcast
bus, accepts no request headers in its handler, and sends unfiltered
cross-project session messages. Before directions or validation evidence use
live events:

1. authenticate the event request;
2. add an authenticated `/events/tasks/:task_id` stream;
3. authorize the requested task;
4. filter every envelope to that task before serialization;
5. make reconnect hydration authoritative;
6. add direction and validation events to the exhaustive UI event contract.

Same-origin EventSource sends cookies. Supported cross-origin UI deployment must
use credentials explicitly and a narrow CORS policy.

Event names:

```text
execution_direction.created
execution_direction.applied
execution_direction.queued
execution_direction.rejected
validation_milestone.published
validation_milestone.updated
lifecycle.step
```

## Native Worker Delivery Contract

At the start of each reply-loop iteration, after prior assistant/tool results
are durable and before the next provider stream:

1. ask the host capability to resolve the current task attempt and session;
2. start a database transaction;
3. select the oldest eligible pending direction for the exact run, attempt, and
   session using row locking;
4. verify task/run/attempt/session are still eligible;
5. insert exactly one `role=user` session message containing typed provenance;
6. mark the direction applied with `applied_before_turn`;
7. commit;
8. append that same message to the in-memory conversation;
9. emit `execution_direction.applied`;
10. begin the provider request.

The host capability owns the message insert and direction transition in one
repository transaction. Keeping that operation behind a capability boundary
allows a later external `WorkerSessionDriver` to implement or reject steering
without pretending it has direct database access.

The message insert and applied transition must be one repository transaction.
Marking a row applied before its transcript message exists creates lost
directions; inserting the message without marking the row creates duplicates.

No direction is injected during:

- an active provider stream;
- a tool mutation;
- compaction;
- finalization;
- reviewer execution.

Stop remains cancellation. A direction waiting behind a long command visibly
stays pending; v1 does not pretend it can safely pre-empt arbitrary side effects.

## Task Decomposition Rules For Guided Work

Guided planning changes task shape. A guided implementation task should:

- produce one coherent user-checkable change;
- target a short inspection window rather than a broad subsystem;
- name its validation adapter and expected artifact;
- declare whether publication blocks the next wave;
- avoid combining contract design, backend implementation, UI implementation,
  and migration unless the milestone genuinely requires the vertical slice;
- keep contract changes in proposal reconciliation rather than steering.

For API v0, a good first task is:

> Publish the OpenAPI operation plus deterministic success/error fixtures and a
> cockpit runner. No database implementation yet.

The next task may implement persistence against that approved contract. This is
the concrete way interaction affects task size and deliverables.

## Failure Modes And Mitigations

| Failure | Required behavior |
|---|---|
| Duplicate Send click/retry | Idempotency key returns the original direction |
| Worker crashes before claim | Pending row survives as queued; replacement targeting requires confirmation |
| Crash during apply | Message insert and status transition commit together or neither does |
| Session replaced while UI is stale | Server returns queued/stale-target status; never inject into an unrelated role |
| Task finishes before steer lands | Reject with `task_finished`; preserve the text and offer explicit follow-up |
| Long-running destructive tool | Show pending; Stop is separate; no unsafe mid-tool injection |
| SSE disconnect/lag | Rehydrate composed durable state, then resume live stream |
| Unauthorized actor or spoofed role | Derive identity server-side and fail closed |
| Contract-changing steer | Require confirmation and proposal/task amendment path |
| Artifact contains secrets or huge output | Validate, cap, redact, and reject unsafe payloads |
| Approval holder disappears | Configurable timeout/escalation; do not silently approve |
| Guided concurrency outruns person | Default one active implementation task and hold only where policy requires |

## Observability

Metrics:

```text
direction_send_total{intent,result}
direction_apply_latency_seconds
direction_pending_age_seconds
direction_queued_total{reason}
direction_rejected_total{reason}
guided_active_tasks
validation_milestone_total{kind,status,gate}
validation_wait_seconds
task_event_stream_connections
task_event_stream_rehydrate_total{reason}
```

Structured logs include direction id, task/run/attempt/session ids, state
transition, and latency. They do not include direction body or validation
payload by default.

The cockpit must show stale/pending directions and the exact active target. An
operator should not need database access to determine whether guidance landed.

## Test Plan

### Repository/state machine

- idempotent insert and monotonic direction transitions;
- oldest eligible direction wins;
- no reviewer-session injection;
- terminal and stale-session guards;
- actor spoof attempts;
- validation schema/size/secret rejection;
- policy resolution snapshot precedence.

### Reply loop

- direction arriving after a tool result appears exactly once before the next
  provider request;
- crash boundary reconstructs the applied user message without duplication;
- compaction preserves direction provenance;
- replacement attempt does not receive stale steering until explicitly re-targeted;
- cancellation and direction arrival race has a deterministic outcome.

### API/event boundary

- unauthenticated and unauthorized task event subscriptions fail;
- task A never receives task B envelopes;
- reconnect hydration repairs dropped events;
- exhaustive UI event decision table covers every new event.

### UI

- pending/applied/queued/rejected receipts;
- lifecycle stage appears before the first session exists;
- human directions are visible in history;
- API fixture v0 is runnable and labels contract revision;
- CI/review/run panels use durable state;
- responsive tabs and keyboard-accessible composer;
- Stop cannot be confused with Send.

### End-to-end acceptance scenario

1. create a guided API-v0 task;
2. worker publishes an OpenAPI-backed HTTP fixture milestone;
3. user runs success and error fixtures;
4. worker starts the next implementation turn;
5. user sends a course correction during a tool call;
6. UI shows pending, then applied before the next provider turn;
7. worker follows the correction and publishes updated evidence;
8. reconnect the browser and prove the complete history reconstructs;
9. finish through existing review/CI;
10. compare an autonomous task and prove it still runs without human gates.

## Rollout Plan

Use a feature flag and ship checkable vertical increments:

### Slice 0 — Secure read-only cockpit

- authenticate and task-scope session event streaming;
- consume `lifecycle.step`;
- show attempts, sessions, runtime stage, CI, and review in one page;
- keep internal user/tool-result messages hidden and prepare an explicit
  human-direction renderer;
- no execution behavior change.

**Demo:** an operator can explain what a running task is doing, where it is
running, and what evidence/review exists.

### Slice 1 — Native safe-boundary steer

- direction table/repository/API/events;
- composer and delivery receipts;
- atomic reply-loop apply;
- Stop remains existing kill path;
- owner/admin or agreed v1 permission gate.

**Demo:** a direction sent during a tool call is durably applied exactly once
before the next provider turn and survives browser/worker restart.

### Slice 2 — API-v0 validation milestone

- milestone envelope and `http_fixture` adapter;
- authenticated deterministic runner;
- disposition UI and publication events;
- planner readiness rule for guided API tasks.

**Demo:** a person exercises contract-backed dummy success/error responses
before persistence implementation starts.

### Slice 3 — Guided policy and pacing

- policy inheritance and run snapshot;
- guided decomposition prompt/rules;
- one-active-implementation-task default;
- publish-and-continue and approval-required wave behavior.

**Demo:** autonomous remains high-throughput; guided leaves a real inspection
window and only blocks when configured.

### Slice 4 — External drivers and richer previews

- capability-negotiated `WorkerSessionDriver`;
- ACP/Codex adapters;
- UI/CLI/data/infrastructure validation adapters;
- sandboxed live preview runtime if justified by usage.

## Rollback Plan

- Feature flag disables cockpit mutations while leaving durable rows readable.
- Disabling guided dispatch converts not-yet-started guided tasks to the
  effective project default; active runs retain their immutable snapshot.
- Pending directions remain visible and are marked superseded, never deleted.
- Milestones remain historical evidence even if their runner is disabled.
- The autonomous dispatch and existing task session view remain operational
  throughout Slices 0–3.
- Schema migrations are additive. Do not drop direction or milestone tables in
  a rollback release.

## Alternatives Considered

### Add a composer that writes task comments

Rejected. User comments are intentionally excluded from worker feedback, actor
fields are currently client-supplied, and comments have no delivery identity,
ordering, target, or exact-once state.

### Send messages directly over the runtime stream

Rejected as the source of truth. It is low latency but loses guidance on worker
disconnect/crash. A frame may wake the worker after the direction is durable.

### Reuse task-arbitration directives

Rejected. Arbitration is a one-shot recovery instruction tied to a hold cycle
and monitored reopen. Live steering is ordered, repeatable normal operation.

### Stop and respawn the worker for every course correction

Rejected for the normal path. It is expensive, destroys flow, and makes
interaction depend on full checkpoint/resume correctness. It remains a visible
fallback when a driver lacks next-turn steering.

### Generic live worker port proxy

Deferred. Kubernetes networking, authentication, lifecycle cleanup, port
collision, and SSRF make it a separate security product. Durable typed fixtures
prove the interaction model with a much smaller blast radius.

### Adopt another agent board as Djinn's source of truth

Rejected. Vibe/Cline-like UX is useful, but Djinn's versioned proposal and
reconciled graph remain the governed durable unit. Adapt the operator patterns;
do not replace the control plane.

## Open Questions Requiring Owner Decision

1. V1 steering authorization: task creator + admin only, or the broader existing
   proposal-editor roles?
2. Does Slice 1 expose explicit Enqueue, or only Steer + Stop with visible late
   delivery handling?
3. Does Guided default to `publish_continue` as recommended, or
   `approval_required`?
4. May autonomous switch to guided during an active run? The recommended first
   release applies profile changes to the next run only.
5. How long may an approval gate wait before escalation, and who is notified?
6. Should the first fixture runner return HTTP over an authenticated endpoint or
   execute entirely in the browser from a signed immutable fixture?

These choices affect product policy, not the technical feasibility of the
feature.
