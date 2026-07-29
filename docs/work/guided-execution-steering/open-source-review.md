# Guided execution — open-source repository review

Date: 2026-07-29. Scope: 15 public, unarchived MIT/Apache-2.0 repositories.
Facts below come from pinned repository revisions. Strategic conclusions are
explicitly labeled as inferences.

**Revision note (2026-07-29):** The later source pass found broader current
Codex goal/subagent/worktree behavior and Kilo's documented Gas Town
orchestration product. The feature-complete comparison in
`open-source-deep-dive.md` supersedes this compact matrix where they differ.

## Executive verdict

The earlier positioning was too generous to Djinn.

Open source already contains nearly every individual part of the proposed
experience:

- interactive, plan, approval, and full-auto modes;
- next-turn steering, interruption, and queued/follow-up input;
- persistent plans and editable todo lists;
- isolated worktrees and parallel agents;
- dependency-linked task boards;
- human workflow gates and pause/resume;
- diff comments, previews, test loops, and isolated reviewers;
- living specifications with plan/task regeneration and convergence loops.

Djinn cannot credibly differentiate on “proposal to tasks,” “agents work until
done,” or “humans can steer.” Those claims are now commodity.

The sampled evidence leaves one stronger combination:

> A signed proposal contract whose revisions are reconciled by the runtime
> against an in-flight, multi-project dependency graph, with isolated
> replaceable workers, role-based reviewer/rejection loops, and durable steering
> and validation provenance.

This is an inference from the inspected sample, not proof that no other project
implements it.

## Repository snapshot

| Repository | License | Revision |
|---|---|---|
| [openai/codex](https://github.com/openai/codex) | Apache-2.0 | `9a6668f674d7` |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | Apache-2.0 | `5dc9490bb35f` |
| [cline/cline](https://github.com/cline/cline) | Apache-2.0 | `912c46781808` |
| [cline/kanban](https://github.com/cline/kanban) | Apache-2.0 | `87cfd6420344` |
| [Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode) | MIT | `bba2dba0a8c5` |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | MIT core | `5086cbbed756` |
| [continuedev/continue](https://github.com/continuedev/continue) | Apache-2.0 | `5522c6f44ca0` |
| [aaif-goose/goose](https://github.com/aaif-goose/goose) | Apache-2.0 | `404cd28d15b6` |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | MIT | `7565e03536d1` |
| [plandex-ai/plandex](https://github.com/plandex-ai/plandex) | MIT | `e2d772072efa` |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | Apache-2.0 | `4deb7eca8f38` |
| [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | MIT | `a83fcae82d2a` |
| [github/spec-kit](https://github.com/github/spec-kit) | MIT | `f8e474d6fd63` |
| [gptme/gptme](https://github.com/gptme/gptme) | MIT | `2b7d77201668` |
| [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | Apache-2.0 | `3499c84f7b8e` |

GPT Pilot was inspected but excluded from the count because its current
FSL-1.1-MIT license is source-available, not presently OSI open source.
The archived Roo Code repository was also excluded.

## What each repository actually does

| Repository | Durable unit | Human control and autonomy | Validation/review | Orchestration and relevance to Djinn |
|---|---|---|---|---|
| [Codex](https://github.com/openai/codex/blob/9a6668f674d74b35418fa534b3b6285a315d0765/codex-rs/app-server/README.md) | thread/turn | steer expected turn, queue future input, interrupt; sandbox/approval policies | diff, tests, review surfaces | Strong interaction protocol; session-centric rather than a durable delivery graph |
| [Aider](https://github.com/Aider-AI/aider/blob/5dc9490bb35f9729ef2c95d00a19ccd30c26339c/aider/website/docs/usage/modes.md) | conversation | per-message or sticky code, ask, architect, help modes | automatic lint/test/fix after edits | Excellent tight human loop; no dependency graph or multi-agent control plane |
| [Cline](https://github.com/cline/cline/blob/912c4678180854399e9b20106311dd763396c775/docs/core-workflows/task-management.mdx) | self-contained task/session | Plan↔Act cycling, approvals or auto-approve, interrupt/resume | Git checkpoints, diffs, compiler/linter feedback | Tasks retain conversation and decisions; still primarily a session product |
| [Cline Kanban](https://github.com/cline/kanban/blob/87cfd6420344d188ae2251adf705acfd16d46be2/README.md) | card/worktree | monitor TUI, inline comments return feedback, auto-commit/PR optional | checkpoint-scoped diffs and runnable script shortcuts | Dependency-linked cards auto-start in isolated worktrees. Closest visual overlap, but explicitly a research preview |
| [Kilo Code](https://github.com/Kilo-Org/kilocode/blob/bba2dba0a8c50feeb71c1181846f0d412fb52189/packages/kilo-docs/pages/code-with-ai/agents/orchestrator-mode.md) | session plus persistent todo | Plan/Code/Debug agents; allow/ask/deny permissions; editable todo approvals | review agent, self-checking, checkpoints | Full-access agents launch concurrent isolated subagents; summaries return to the parent session |
| [OpenHands Agent Canvas](https://github.com/OpenHands/OpenHands/blob/5086cbbed756d0995bfc99a9ff663b2719b4d69a/README.md) | conversation/automation | live conversations plus scheduled or webhook automations | logs and agent-specific review capabilities | Self-hosted control center over OpenHands, Codex, Claude, Gemini, or ACP backends; strong provider-neutral threat |
| [Continue](https://github.com/continuedev/continue/blob/5522c6f44ca0ac3528b37244818fbfa39b5af470/docs/cli/tool-permissions.mdx) | session | plan, normal, and auto modes; allow/ask/exclude policies; AskQuestion; resume/fork | diff/review commands and background-job status | Clean session and permission model, but no durable task dependency graph |
| [Goose](https://github.com/aaif-goose/goose/blob/404cd28d15b620575a3753f83c047f76e7ef0cdf/documentation/docs/guides/recipes/recipe-reference.md) | session or reusable recipe | interactive/headless; autonomous, manual, smart approval, chat-only; plan confirmation | structured response schemas and retry success checks | Recipes support subrecipes and automation, but are reusable workflow definitions rather than an evolving delivery graph |
| [OpenCode](https://github.com/anomalyco/opencode/blob/7565e03536d19e850f9996c407f9bf5e932b5f7a/packages/web/src/content/docs/agents.mdx) | session | Build/Plan primary agents, allow/ask/deny, auto mode, undo/resume | session undo restores messages and file changes | Primary agents launch multiple parallel subagents; orchestration returns summaries to the parent conversation |
| [Plandex](https://github.com/plandex-ai/plandex/blob/e2d772072efadbe41d2946d97d79be55532dbab5/docs/docs/core-concepts/autonomy.md) | versioned plan | five autonomy levels from manual to full; background connect/stop | version-controlled pending-change sandbox, diff/reject/apply, test/debug rollback | Closest autonomy configuration prior art; a plan is still essentially a project conversation, not a cross-project role graph |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban/blob/4deb7eca8f381f7cbc1f9d15515a9ab8f8009053/docs/core-features/monitoring-task-execution.mdx) | task attempt/workspace | real-time follow-ups, approvals, message replay, agent-profile switch | preview, cleanup scripts, inline diff review returning task to In Progress | Task attempts, subtasks, branches, parallel sessions, and multi-repo workspaces make this the closest interaction UX threat |
| [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent/blob/a83fcae82d2a08f0ee0c688f9d137b3566c097f8/src/minisweagent/agents/interactive.py) | run trajectory | human, confirm, or yolo modes; interrupt injects user input; exit can request another task | full trajectory with commands, output, cost, status, and patch | Minimal loop-until-exit reference; intentionally lacks higher-level orchestration |
| [Spec Kit](https://github.com/github/spec-kit/blob/f8e474d6fd63cebd3c3a1ecf07f4762dfeecd754/docs/reference/workflows.md) | spec artifact set plus workflow run | human gates; pause/resume exact step; living-spec revision models | independently testable user-story slices; analyze/converge loop | Strongest conceptual overlap: spec→plan→tasks, loops, fan-out/fan-in, gates, and convergence. Primarily a harness, not Djinn's distributed runtime |
| [gptme](https://github.com/gptme/gptme/blob/2b7d7720166873e223573af7e59ee5a6edc5b2f1/docs/agent/verifier-profile.md) | persistent agent workspace/task queue | interactive confirmations or review-gated autonomous run loops | isolated read-only verifier subagent in a throwaway worktree | Durable “git-tracked brain,” tasks, lessons, and scheduled/event loops; persistent agent rather than proposal-scoped delivery |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/3499c84f7b8e70c86600e7cd2c67a7c65a667f5e/docs/cli/model-steering.md) | session plus plan/todos | formal editable plan approval; next-turn steering; approval modes; isolated worktrees | live todos, Git/conversation checkpoints, tests via tools | Closest steering contract: classifies hints as new work or context, minimally updates tasks, then injects next turn |

## Market clusters

### Session-first coding agents

Codex, Aider, Cline, Kilo, Continue, OpenCode, and Gemini optimize the
human-agent conversation. Their plans, todos, checkpoints, and subagents mainly
serve the active session.

**Djinn lesson:** borrow their steering and approval semantics, but do not make
the transcript the system of record.

### Workflow and specification harnesses

Goose recipes, Plandex plans, and Spec Kit workflows persist more structure than
a chat. Spec Kit now gets uncomfortably close to Djinn's proposal decomposition
story.

**Djinn lesson:** the work graph must be executable and reconciled at runtime.
Markdown generation alone is not differentiation.

### Agent control planes and task boards

OpenHands Agent Canvas, Cline Kanban, and Vibe Kanban run multiple agents across
isolated environments and expose monitoring/review controls.

**Djinn lesson:** worktree isolation, parallelism, live logs, inline comments,
and previews are table stakes. Governance across dependency and proposal
changes is the remaining wedge.

### Autonomous loop references

mini-SWE-agent and gptme show opposite ends: a tiny loop with full trajectories,
and a long-lived autonomous agent with a git-tracked brain and verifier roles.

**Djinn lesson:** keep workers replaceable and bind durable state to the work
contract, not to a personality or one endless context.

## Patterns Djinn should adapt

1. **Gemini's next-turn steering path**
   - acknowledge immediately;
   - inject at a safe turn boundary;
   - classify as context or new work;
   - apply the smallest task-plan change.
   - Djinn addition: classifier cannot mutate the signed contract without a
     confirmation and proposal reconciliation event.

2. **Plandex's autonomy matrix**
   - independently configure continuation, context, application, execution,
     debugging, and commits.
   - Djinn addition: present two friendly presets while persisting typed
     execution, message, validation, and scheduler policies.

3. **Spec Kit's workflow primitives**
   - gates, loops, conditions, fan-out/fan-in, pause/resume, overlays.
   - Djinn addition: compile those semantics into auditable graph transitions
     owned by the coordinator.

4. **Cline/Vibe's review experience**
   - one isolated attempt per task;
   - show latest action, cumulative and scoped diff, preview, and processes;
   - inline feedback returns the task to active work.
   - Djinn addition: preserve feedback provenance across replacement workers and
     later proposal revisions.

5. **gptme's isolated verifier**
   - a verifier cannot edit the work it judges and runs in a throwaway worktree.
   - Djinn addition: make the restriction hard policy, not only prompt posture.

## Traps to avoid

- Treating session todos as the durable work graph.
- Letting an agent silently rewrite acceptance criteria.
- Using manual card linking as the only dependency model.
- Equating auto-approve or permission bypass with product-level autonomy.
- Calling undo snapshots, resume state, and user validation all “checkpoints.”
- Auto-starting dependency waves faster than guided users can inspect them.
- Making a preview mandatory when it provides no decision-quality evidence.
- Using a chat transcript as the only audit trail for multi-agent execution.

## Revised positioning

Do not position Djinn as “an open-source autonomous coding agent with human
steering.” That market is packed and the sentence describes half the table.

Position it as:

> A governed, provider-neutral software-delivery control plane that turns a
> signed proposal into a reconciled multi-project execution graph, then lets
> teams choose autonomous or guided operation without losing contract integrity,
> review independence, or execution provenance.

The claim needs a validation test before becoming marketing language:

1. Change a signed proposal while several tasks are complete, running, queued,
   and rejected across two repositories.
2. Show exactly which nodes continue, finish then stop, amend, invalidate, or
   regenerate.
3. Replace a worker/model mid-task.
4. Prove steering and validation evidence remain attached to the correct graph
   node and contract revision.
5. Demonstrate that none of the sampled repositories can reproduce the same
   flow without substantial custom orchestration.
