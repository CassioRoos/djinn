# Competitor Findings Index

Date: 2026-07-29

This is the discovery surface for the competitor research. It does not duplicate
the full profiles:

- the canonical feature/strength/weakness/leverage analysis for the 15 inspected
  repositories is in
  [`open-source-deep-dive.md`](./open-source-deep-dive.md);
- pinned repository revisions and source paths are in
  [`open-source-review.md`](./open-source-review.md);
- cross-product architectural differences are in
  [`competitor-difference-leverage-map.md`](./competitor-difference-leverage-map.md);
- Djinn's resulting category and market claim are in
  [`market-positioning.md`](./market-positioning.md).

## Canonical Fields

Every full repository profile answers:

1. What is the product's durable unit?
2. What are its key features?
3. What does it do unusually well?
4. Where is it weak or incomplete?
5. What should Djinn borrow or integrate?
6. What should Djinn not copy?
7. Where is Djinn better?
8. Where is Djinn worse?
9. How large is the competitive threat?

## Fifteen Inspected Repository Findings

### 1. OpenAI Codex

- **Decisive finding:** Richest combined interactive surface in the inspected
  set: long-running goals, steering, interruption, structured events, visible
  subagents, worktrees, and app-server integration.
- **Strength:** Developer interaction and a mature programmable execution
  runtime.
- **Weakness:** Its durable center remains the session/goal rather than a signed
  cross-project delivery contract.
- **Threat to Djinn:** High as an execution platform; lower as a governed
  proposal-graph owner.
- **Djinn leverage:** Build a native app-server driver and copy explicit
  delivery/capability semantics.
- **Djinn edge:** Signed proposal governance, graph reconciliation, and
  role-enforced review across disposable sessions.
- **Full profile:** [Codex findings](./open-source-deep-dive.md#1-openai-codex).

### 2. Aider

- **Decisive finding:** The best reference for the shortest reliable
  edit-lint-test-diff-commit loop.
- **Strength:** Fast feedback, strong Git ergonomics, and a legible pair-coding
  loop.
- **Weakness:** Narrow session scope; no durable multi-task delivery control
  plane.
- **Threat to Djinn:** Low direct threat, high benchmark for worker efficiency.
- **Djinn leverage:** Put Aider's validation rhythm inside every implementation
  attempt.
- **Djinn edge:** Multi-project orchestration, persistent governed scope, and
  independent review.
- **Full profile:** [Aider findings](./open-source-deep-dive.md#2-aider).

### 3. Cline

- **Decisive finding:** Recovery-first interactive agent design built around
  persistent tasks, approval, checkpoints, and resumption.
- **Strength:** IDE-native visibility, explicit tool approval, and practical
  recovery.
- **Weakness:** The task/session is the durable center; organization-wide graph
  governance is not its main product.
- **Threat to Djinn:** Medium; strong UX standard, weak direct orchestration
  overlap.
- **Djinn leverage:** Adapt split workspace/conversation recovery and visible
  checkpoint history.
- **Djinn edge:** Proposal revision, dependency coordination, and enforced
  reviewer roles.
- **Full profile:** [Cline findings](./open-source-deep-dive.md#3-cline).

### 4. Cline Kanban

- **Decisive finding:** Dependency-linked cards automatically launch isolated
  worktree tasks and route diff feedback back to agents.
- **Strength:** Makes parallel agent work visually operable.
- **Weakness:** Board/task state is closer to the product center than a signed,
  revisioned delivery contract.
- **Threat to Djinn:** High on operator UX; medium on governed orchestration.
- **Djinn leverage:** Adapt graph visualization, worktree attempts, scoped diffs,
  and inline feedback.
- **Djinn edge:** Reconciled proposal graph and cross-project contract
  governance.
- **Full profile:** [Cline Kanban findings](./open-source-deep-dive.md#4-cline-kanban).

### 5. Kilo Code And Gas Town

- **Decisive finding:** Closest full orchestration analogue: persistent towns,
  beads, dependency convoys, specialized roles, reconciliation, review, and
  escalation.
- **Strength:** Broad always-on orchestration story and managed scaling.
- **Weakness:** The initially inspected open repository exposed documentation
  and assets rather than the whole platform implementation; current managed
  product claims still require operational proof.
- **Threat to Djinn:** Very high—the most direct category competitor.
- **Djinn leverage:** Use Gas Town as a competitive acceptance suite, not an
  implementation dependency.
- **Djinn edge:** Stronger signed proposal/revision model and explicit in-flight
  graph reconciliation, if proven end to end.
- **Full profile:** [Kilo/Gas Town findings](./open-source-deep-dive.md#5-kilo-code-and-gas-town).

### 6. OpenHands

- **Decisive finding:** Broadest open, model-neutral agent platform and backend
  boundary, now paired with a visual parallel-agent control surface.
- **Strength:** SDK, agent server, sandboxing, remote execution, custom agents,
  and several model/runtime choices.
- **Weakness:** Less opinionated about signed product scope and cross-project
  delivery governance.
- **Threat to Djinn:** Very high platform threat.
- **Djinn leverage:** Adapt the backend registry/lifecycle boundary or integrate
  OpenHands as a worker driver.
- **Djinn edge:** Governed proposal-to-graph execution and enforced validation
  provenance.
- **Full profile:** [OpenHands findings](./open-source-deep-dive.md#6-openhands).

### 7. Continue

- **Decisive finding:** Clean separation between operating mode and granular
  permission policy.
- **Strength:** Understandable Plan/Normal/Auto behavior and Allow/Ask/Exclude
  controls.
- **Weakness:** Session and IDE/TUI workflow remain the center; no equivalent
  durable delivery graph.
- **Threat to Djinn:** Medium as a policy/UX standard, low as a direct control
  plane.
- **Djinn leverage:** Keep autonomy, permissions, validation gates, and pacing
  as independent policies.
- **Djinn edge:** Cross-session task graph and proposal governance.
- **Full profile:** [Continue findings](./open-source-deep-dive.md#7-continue).

### 8. Goose

- **Decisive finding:** Best typed bridge between interactive agents and
  reusable headless workflow recipes.
- **Strength:** Parameterized recipes, schemas, retries, extensions, and ACP
  support.
- **Weakness:** Recipes execute work but do not replace Djinn's governed
  multi-project graph and review lifecycle.
- **Threat to Djinn:** Medium; stronger partner/integration candidate than
  direct replacement.
- **Djinn leverage:** Import recipe concepts for typed inputs/outputs and add an
  ACP driver where capabilities conform.
- **Djinn edge:** Durable proposal scope, orchestration, and validation
  disposition.
- **Full profile:** [Goose findings](./open-source-deep-dive.md#8-goose).

### 9. OpenCode

- **Decisive finding:** Compact, legible terminal agent with modes, permissions,
  parallel subagents, and ACP interoperability.
- **Strength:** Small understandable interaction model and broad provider
  support.
- **Weakness:** Session-first; persistent delivery governance sits outside it.
- **Threat to Djinn:** Medium as an execution engine and ecosystem.
- **Djinn leverage:** ACP adapter and simple permission vocabulary.
- **Djinn edge:** Signed scope, dependency state, attempts, and independent
  review across sessions.
- **Full profile:** [OpenCode findings](./open-source-deep-dive.md#9-opencode).

### 10. Plandex

- **Decisive finding:** Strongest versioned plan history, autonomy presets,
  branches, rewind, and pending-change review.
- **Strength:** Makes agent plans and unapplied changes durable and inspectable.
- **Weakness:** Plan workspace is not the same as an organization-wide
  proposal/dependency/reviewer control plane.
- **Threat to Djinn:** Medium-high on autonomy/history/review semantics.
- **Djinn leverage:** Adapt versioned operator events, autonomy presets, and
  pending-change navigation.
- **Djinn edge:** Runtime graph reconciliation and enforced role lifecycle.
- **Full profile:** [Plandex findings](./open-source-deep-dive.md#10-plandex).

### 11. Vibe Kanban

- **Decisive finding:** Best inspected guided operator experience: task
  attempts, streaming logs, follow-ups, approvals, previews, diffs, and
  review-to-rework.
- **Strength:** Immediate operational clarity and attractive multi-agent task
  workflow.
- **Weakness:** Task board/attempt remains closer to the source of truth than a
  signed proposal graph with runtime revision reconciliation.
- **Threat to Djinn:** Very high on user experience and early adoption.
- **Djinn leverage:** Adapt the cockpit, validation, diff, preview, and feedback
  patterns.
- **Djinn edge:** Proposal governance, cross-project dependency graph, and
  durable causal provenance—if the cockpit exposes them clearly.
- **Full profile:** [Vibe Kanban findings](./open-source-deep-dive.md#11-vibe-kanban).

### 12. mini-SWE-agent

- **Decisive finding:** A useful autonomous attempt protocol needs very little:
  observation, action, result, cost, trajectory, and terminal state.
- **Strength:** Minimal, auditable, benchmarkable loop.
- **Weakness:** Deliberately not an operator product or orchestration control
  plane.
- **Threat to Djinn:** Low direct threat; high value as a complexity check.
- **Djinn leverage:** Keep `WorkerSessionDriver` and attempt events small.
- **Djinn edge:** Everything above the worker loop: scope, graph, recovery,
  validation, and review.
- **Full profile:** [mini-SWE-agent findings](./open-source-deep-dive.md#12-mini-swe-agent).

### 13. GitHub Spec Kit

- **Decisive finding:** Strongest open specification-to-plan-to-task artifact
  compiler and workflow primitive set.
- **Strength:** Inspectable living artifacts, structured decomposition, gates,
  and reusable workflow steps.
- **Weakness:** It is primarily a harness/artifact system; runtime persistence,
  enforcement, and feedback flow are left to integrations and teams.
- **Threat to Djinn:** High overlap in authoring, low direct runtime threat.
- **Djinn leverage:** Import/compile Spec Kit artifacts into Djinn proposals,
  epics, tasks, dependencies, and validation milestones.
- **Djinn edge:** Durable execution enforcement, attempts, review loops, and
  in-flight reconciliation.
- **Full profile:** [Spec Kit findings](./open-source-deep-dive.md#13-github-spec-kit).

### 14. gptme

- **Decisive finding:** Strongest persistent-agent workspace, Git-tracked memory,
  lessons, schedules, and isolated-verifier pattern.
- **Strength:** Long-lived continuity and explicit learning artifacts.
- **Weakness:** Persistent agent memory can become hidden, personality-bound
  project truth.
- **Threat to Djinn:** Medium on continuity and autonomous operations.
- **Djinn leverage:** Adapt isolated verification and reviewable scoped learning.
- **Djinn edge:** Disposable workers and proposal-scoped portable truth.
- **Full profile:** [gptme findings](./open-source-deep-dive.md#14-gptme).

### 15. Gemini CLI

- **Decisive finding:** Most complete inspected ACP implementation plus useful
  plan/todo and steering-scope classification prior art.
- **Strength:** Protocol interoperability, provider ecosystem, interactive
  steering, and explicit planning.
- **Weakness:** Session/plan remains authoritative; it does not provide Djinn's
  governed delivery graph.
- **Threat to Djinn:** High as an interoperable execution engine.
- **Djinn leverage:** Primary ACP conformance target and classification reference.
- **Djinn edge:** Signed scope, cross-project orchestration, independent review,
  and graph-linked evidence.
- **Full profile:** [Gemini CLI findings](./open-source-deep-dive.md#15-gemini-cli).

## Additional Commercial And Adjacent Findings

These products were included in the commercial/market comparison but were not
part of the original pinned 15-repository teardown.

### Claude Code

- **Decisive finding:** Interaction, permission modes, background/parallel
  agents, checkpoints, rewind, diff, review, and safety policy are converging
  into a broad developer operating environment.
- **Strength:** Excellent conversational loop, modes ranging from plan to auto,
  granular permissions, sandboxing, worktree agents, and recovery.
- **Weakness:** Boundaries stated only in a compacted conversation can be lost;
  the session remains the durable center rather than a signed delivery graph.
- **Threat to Djinn:** Very high as the everyday developer interface.
- **Djinn leverage:** Use Claude as a worker; adapt clear permission modes,
  protected-path concepts, diff/review rhythm, and background-agent visibility.
- **Djinn edge:** Durable contract changes, graph coordination, and evidence
  that survives conversation compaction/replacement.
- **Sources:** [permission modes](https://code.claude.com/docs/en/permission-modes),
  [how Claude Code works](https://code.claude.com/docs/en/how-claude-code-works),
  [commands and background work](https://code.claude.com/docs/en/commands).

### Cursor

- **Decisive finding:** The IDE can make remote asynchronous agents feel like a
  natural extension of interactive coding.
- **Strength:** Strong distribution, remote isolated machines, agent status,
  follow-ups, and takeover.
- **Weakness:** Cursor owns the IDE/session experience; durable organizational
  delivery governance is not its main abstraction.
- **Threat to Djinn:** High on adoption and interaction, medium on orchestration.
- **Djinn leverage:** Adapt follow-up/takeover UX and integrate through a driver
  only where a stable structured interface exists.
- **Djinn edge:** Proposal governance and execution history independent of one
  IDE/vendor.
- **Source:** [Cursor Background Agents](https://docs.cursor.com/background-agent).

### GitHub Copilot

- **Decisive finding:** GitHub is turning session steering, queueing, isolated
  workspaces, cloud execution, review, history, and enterprise controls into a
  repository-native agent platform.
- **Strength:** Unmatched GitHub distribution and ownership of repository,
  issue, PR, identity, policy, and review surfaces.
- **Weakness:** GitHub/session-centric; third-party agents do not always receive
  equal steering capabilities.
- **Threat to Djinn:** Highest distribution and enterprise threat.
- **Djinn leverage:** Copy explicit delivery modes and event contracts; integrate
  GitHub state while keeping Djinn's proposal graph authoritative.
- **Djinn edge:** Model-neutral multi-project governance and runtime proposal
  reconciliation, if demonstrably better.
- **Sources:** [steering and queueing](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/steering-and-queueing),
  [agent sessions](https://docs.github.com/en/copilot/how-tos/github-copilot-app/agent-sessions),
  [enterprise management](https://docs.github.com/en/copilot/concepts/agents/enterprise-management).

### Devin

- **Decisive finding:** Managed agent sessions are becoming an organization-level
  programmable resource with timelines, tags, playbooks, knowledge, parallel
  execution, messaging, limits, and termination.
- **Strength:** Polished managed autonomy, persistent session operations, and
  organization-level APIs.
- **Weakness:** Closed managed platform and session/PR center create lock-in and
  less transparent internal governance.
- **Threat to Djinn:** High in managed autonomous delivery.
- **Djinn leverage:** Treat its session-management surface as the operational
  benchmark; do not imitate closed worker ownership.
- **Djinn edge:** Open/self-controlled execution, signed proposal governance,
  and replaceable agent runtimes.
- **Source:** [Devin advanced capabilities](https://docs.devin.ai/work-with-devin/advanced-capabilities).

### Kagan

- **Decisive finding:** Structural supervision can be a narrow product: intake
  alignment, isolated execution, reviewer findings, and a human merge gate.
- **Strength:** Clear trustworthy lifecycle with a gate at every transition and
  explicit recognition that some work should not be delegated.
- **Weakness:** OpenCode-specific supervised tasks; intentionally does not own a
  broad multi-project proposal graph.
- **Threat to Djinn:** Medium direct threat, high standard for legible
  supervision.
- **Djinn leverage:** Adapt read-only intake, risk-based delegation, confidence-
  ranked reviewer findings, and explicit merge ownership.
- **Djinn edge:** Autonomous multi-project coordination and runtime
  reconciliation beyond one supervised task.
- **Source:** [Kagan overview](https://docs.kagan.sh/).

### Factory

- **Decisive finding:** Factory is building a broad AI-native software
  development platform, not merely a coding agent: Droid spans interactive and
  background work, Missions orchestrate structured multi-step projects,
  Mission Control streams subagent activity, and Agent Readiness scores the
  organization's ability to support autonomous delivery.
- **Strength:** Unusually complete combination of Spec Mode, independent
  autonomy levels, custom subagents, local/remote computers, code review,
  integrations, enterprise controls, structured Missions, and repository/
  organization readiness measurement.
- **Weakness:** Factory's durable center is still its Droid/Mission platform;
  the public material does not demonstrate Djinn's exact signed proposal,
  in-flight multi-project graph-reconciliation, or graph-linked human
  validation contract.
- **Threat to Djinn:** Very high and direct. Factory overlaps execution,
  orchestration, governance, review, observability, and the "agent-ready
  organization" buyer.
- **Djinn leverage:** Treat Factory's separate Spec/Autonomy controls, Mission
  Control visibility, and readiness criteria as competitive acceptance tests.
  Consider a Droid driver only if Factory exposes a stable session protocol.
- **Djinn edge:** A stronger explicit contract hierarchy—signed proposal,
  revision reconciliation, task graph, direction delivery, validation
  disposition, independent review—if Djinn proves it rather than merely
  documenting it.
- **Sources:** [Factory overview](https://docs.factory.ai/welcome/index),
  [Autonomy Level](https://docs.factory.ai/cli/user-guides/auto-run),
  [Agent Readiness](https://docs.factory.ai/web/agent-readiness/overview),
  [release notes with Mission Control streaming](https://docs.factory.ai/changelog/release-notes).

### Warp Oz

- **Decisive finding:** Oz already claims the multi-harness cloud-agent control
  plane category: it launches, tracks, controls, and orchestrates Claude Code,
  Codex, and Warp agents with multi-repo sandboxes, audit trails, memory,
  access control, CLI/API operation, and hosted or self-hosted environments.
- **Strength:** Cloud scale, explicit multi-harness positioning, hundreds of
  parallel agents, cross-harness memory, automation, auditability, and strong
  operational packaging.
- **Weakness:** Its public product center is agent runs, memory, and cloud
  orchestration; signed product-scope governance, typed validation
  disposition, and proposal-revision reconciliation are not the primary claim.
- **Threat to Djinn:** Very high and direct. "Model-neutral agent control plane"
  is no longer a differentiating category by itself.
- **Djinn leverage:** Use Oz as the benchmark for driver neutrality, cloud
  operations, audit links, CLI/API control, and multi-repository sandboxes.
- **Djinn edge:** Governed intent and causal delivery evidence above the harness:
  proposal revision, graph change, direction target, validation artifact,
  reviewer verdict, and downstream release effect.
- **Sources:** [Oz launch](https://www.warp.dev/blog/oz-orchestration-platform-cloud-agents),
  [multi-harness orchestration](https://www.warp.dev/blog/multi-harness-cloud-agent-orchestration).

### Kiro

- **Decisive finding:** AWS is productizing spec-driven development: structured
  requirements/design/task artifacts, persistent steering, hooks, interactive
  agent work, and autonomous execution are one product surface.
- **Strength:** Strong specification UX, AWS distribution, Bedrock foundation,
  persistent project steering, event-driven hooks, interactive collaboration,
  and an autonomous mode.
- **Weakness:** Specs are primarily workspace/feature artifacts; Kiro does not
  publicly demonstrate Djinn's central cross-project dependency coordinator,
  replaceable role workers, and runtime proposal-reconciliation loop.
- **Threat to Djinn:** High on spec-driven authoring and enterprise adoption;
  medium on full delivery orchestration.
- **Djinn leverage:** Benchmark proposal authoring against Kiro's requirements,
  design, task breakdown, diagrams, steering files, and hooks.
- **Djinn edge:** Governed execution after authoring: cross-project graph,
  durable attempt history, exact steering delivery, typed validation, and
  enforced independent review.
- **Sources:** [AWS Kiro overview](https://aws.amazon.com/documentation-overview/kiro/),
  [Kiro documentation](https://kiro.dev/docs/),
  [interactive and autonomous agent modes](https://kiro.dev/docs/web/using-the-agent/).

### Google Jules

- **Decisive finding:** Google offers a plan-first asynchronous agent that can
  be assigned from GitHub, work in cloud environments, accept feedback before
  and during execution, and scale toward parallel agent tasks.
- **Strength:** Google/GitHub distribution, low-friction asynchronous
  delegation, plan review, interactive feedback, and cloud execution.
- **Weakness:** The task/plan remains the durable center; organization-wide
  governed graphs, typed evidence, and cross-agent review policy are not its
  primary abstraction.
- **Threat to Djinn:** Medium-high as a simple asynchronous execution option,
  lower as a governed control plane.
- **Djinn leverage:** Use Jules as a benchmark for plan approval that does not
  require babysitting, feedback during execution, and issue-to-agent flow.
- **Djinn edge:** Multi-project coordination, durable policy/provenance, worker
  replacement, validation milestones, and proposal-level reconciliation.
- **Sources:** [Jules plan review and feedback](https://jules.google/docs/review-plan/),
  [Jules product](https://jules.google/),
  [Jules documentation](https://jules.google/docs/).

## Competitive Role Map

### Direct category threats

- Factory;
- Warp Oz;
- Kilo Gas Town;
- OpenHands Canvas/platform;
- GitHub Copilot's expanding agent management;
- Vibe Kanban as it expands from task board into orchestration.

### Execution engines Djinn should integrate

- Codex;
- Claude Code;
- Gemini CLI;
- Google Jules;
- Kiro's execution agent;
- OpenCode;
- Cline;
- Goose through ACP where its capability contract fits.

### Artifact/workflow systems Djinn should exchange with

- GitHub Spec Kit;
- Kiro specs;
- Goose recipes;
- Plandex plan/version history concepts.

### UX and reliability references

- Vibe Kanban and Cline Kanban for the operator cockpit;
- Factory Missions/Mission Control and Warp Oz for fleet operations;
- Aider for fast validation;
- Cline and Claude Code for recovery;
- Continue for permission policy;
- gptme for isolated verification;
- mini-SWE-agent for minimal attempt semantics;
- Kagan for supervised intake/review gates.

## Bottom Line

No single competitor supplies every component Djinn needs, but the market
collectively already supplies nearly every individual feature.

Djinn's opportunity is therefore not feature novelty. It is the integrated
contract:

> signed proposal + reconciled multi-project graph + replaceable workers +
> live steering + typed validation evidence + enforced independent review.

The competitor profiles should be used as:

- implementation prior art;
- integration targets;
- UX benchmarks;
- competitive acceptance tests;
- evidence against rebuilding mature agent runtimes.
