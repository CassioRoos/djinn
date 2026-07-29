# Assumptions Review: Guided Execution Cockpit

This review applies the Key Assumptions Check to
`guided-execution-cockpit-spec.md`. Ratings describe current evidence, not
confidence in the product idea.

## Critical Assumptions

| Assumption | Rating | Impact if wrong | Evidence / inversion | Cheapest useful test |
|---|---|---:|---|---|
| Application-level task event authorization can be added without breaking local, headless, or GitHub-App deployments | Untested | Catastrophic security or broken live UI | `/events` is currently global and its handler performs no auth. What if clients depend on anonymous local access? | Contract tests for auth-on and auth-off modes, cross-task isolation, same-origin cookies, and reconnect |
| A direction can be persisted and applied exactly once across process failure | Confident, untested | Severe: lost or duplicate human instructions | The reply-loop boundary and Postgres transaction support exist, but no direction repository or transactional message API exists | Kill the worker before, during, and after the message/status transaction; assert one durable direction message |
| The reply loop can identify the authoritative task run and attempt | Fragile | Severe: steer reaches the wrong worker | `ReplyLoopContext` carries task/session, not task-attempt id. Inverting the assumption exposes reviewer/replacement races | Add target-resolution tests before UI work; reject any mismatch instead of guessing |
| A pending steer remains valid for a replacement worker | Fragile | Severe: stale guidance corrupts a fresh recovery strategy | Replacement attempts may exist because the previous approach failed. Same task does not mean same maneuver | Default replacement transition to `queued`; require explicit re-targeting, then measure how often users approve it |
| Existing `task_timeline` can absorb cockpit state without pagination | Fragile | Severe performance degradation on long tasks | It loads all session messages and exhausts bounded memory-event pages for every session | Seed a task with many sessions/messages/events, measure response size/latency, then implement cursor-based summary-first reads |

## Product Assumptions Worth Testing

| Assumption | Rating | Impact if wrong | Evidence / inversion | Cheapest useful test |
|---|---|---:|---|---|
| One active implementation task creates a useful steering window | Untested | Moderate: needless throughput loss | Dispatch currently exploits parallel capacity. A person may still be unable or unwilling to react at concurrency one | Compare guided limits 1 and 2 on 5–10 real builds; measure useful directions, wait time, and wall-clock completion |
| Users want `publish_continue` as the guided default | Untested | Moderate | It balances flow and visibility in theory. Users may instead expect approval gates or no gates | Prototype the three policies with explicit status text; observe selection and accidental blocking |
| Contract-backed HTTP fixtures are enough to make API-v0 work checkable | Uncertain | Moderate | They validate shape/examples, not persistence, auth, timing, or integration behavior | Run one real API-v0 task; ask the owner to find contract defects using the fixture before implementation |
| Every guided task can publish a meaningful interactive milestone | Fragile | Moderate | Some infrastructure, cleanup, and internal refactors have no honest preview | Require typed automated evidence plus an explicit exception; audit exception rate by task class |
| Users can distinguish course correction from contract mutation | Untested | Severe governance drift | Natural language is ambiguous and classifier confidence is not calibrated | Wizard-of-Oz 20 real directions; independently label local/follow-up/contract-change and measure disagreement |
| Existing role names map cleanly to inspect/steer/approve authority | Untested | Severe unauthorized mutation or unusable feature | The repo has task creators, proposal capabilities, org membership, and admin gates, but no task-steering permission | Write a permission matrix from actual team roles and run authorization table tests |
| Human attention arrives before guided work becomes stale | Untested | Severe: the feature becomes a transcript after the fact | Dispatch pacing helps, but no response-time data exists | Measure milestone-to-first-view and direction latency in a dogfood build before choosing hold timeouts |

## Technical Assumptions Worth Testing

| Assumption | Rating | Impact if wrong | Evidence / inversion | Cheapest useful test |
|---|---|---:|---|---|
| Direct Postgres access from the native slot is the correct claim path | Confident | Moderate coupling | `SlotContext` already owns `Database`; external drivers will not | Keep a host capability boundary even for the native implementation and run it through an in-memory conformance test |
| Event hydration is sufficient recovery after missed SSE messages | Confident | Moderate | The UI already hydrates before connect, but the composed read is unbounded | Add cursor/high-water-mark tests and force a `lagged` event during direction apply |
| Direction bodies can safely enter the persisted provider transcript | Uncertain | Severe prompt injection and secret retention | Human input is inherently untrusted; current task prompts already accept broad content | Add size limits, provenance, telemetry redaction, secret scanning, and adversarial prompt tests |
| An authenticated browser fixture runner is safe enough for v0 | Uncertain | Severe SSRF/data exposure if it becomes a proxy | A deterministic stored response needs no arbitrary outbound networking | Prohibit outbound network and arbitrary target URLs; test method/path/body matching and payload limits |
| Review and CI components can be extracted without duplicating state | Confident | Minor/moderate | They already render durable task data, but are embedded in `TaskDetailPanel` | Component extraction with existing tests plus one cockpit integration story |
| Runtime health can be normalized for UI without exposing sensitive paths | Uncertain | Moderate information exposure | Sessions currently include `workspace_path`; runtime errors/log tails may include secrets | Define a redacted `RunSummary` DTO and snapshot-test forbidden fields |

## Solid Ground

- **Verified:** Djinn has an observation-only task session page and hides all
  user-role messages.
- **Verified:** session messages and activity are durable and the UI already
  merges them with live output.
- **Verified:** the reply loop persists assistant/tool results before the next
  provider request, providing a safe next-turn seam.
- **Verified:** task comments and arbitration directives have incompatible
  semantics for normal live steering.
- **Verified:** lifecycle stage events already exist but are not presented by a
  UI consumer.
- **Verified:** existing CI/review data and runtime lifecycle abstractions can
  supply a consolidated operational view.
- **Verified:** the current global event route is not an acceptable transport
  for new human guidance or validation evidence without an application-level
  security boundary.

## Design Changes Made From This Review

1. Replacement sessions do not automatically inherit an unclaimed steer. The
   item becomes queued and requires explicit re-targeting.
2. The UI does not unhide all `role=user` messages. It renders only messages
   carrying explicit human-direction provenance.
3. The composed cockpit read requires cursor-based, summary-first history;
   extending today's unbounded full timeline is not acceptable.
4. The native implementation uses a host capability boundary so the later
   `WorkerSessionDriver` does not need to emulate direct database access.
5. One-active-task guided pacing and `publish_continue` remain measured rollout
   defaults, not baked-in universal truths.
