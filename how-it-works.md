# How Self-Steering Software Engineering Works

The central idea behind **self-steering software engineering** is to move a coding agent from being a pure task executor to operating inside an engineering system with technical judgment — one that can question its own plan, discover simpler paths, verify alternatives independently, and improve how it works over time.

A conventional coding agent asks:

> *How do I implement what I've been asked to build?*

A self-steering engineering system also asks:

> *Is there a simpler solution already in the codebase? Should the technical plan change before unnecessary complexity hardens? How do we prevent the same blind spot next time?*

This repository describes an engineering methodology, **not a software framework or agent to install**. The goal is to make existing coding agents (such as Claude Code, Codex, or Copilot) more effective by improving the environment and workflow around them — without retraining the underlying model.

---

## 1. Three concurrent feedback loops

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

Self-steering software engineering organizes feedback into three concurrent loops:

- **Inner loop — Execution** *(Implement → Test → Review → Correct → Integrate)*
  Writes code for the current task, runs checks, and integrates changes. Modern coding agents are already fast here.
- **Outer loop — Strategy** *(Observe → Reassess → Investigate → Adapt → Continue)*
  Questions whether the current technical plan is still the right one — even when CI is green — and tests better approaches before complexity hardens.
- **Learning loop — Capability** *(Observe → Hypothesize → Experiment → Evaluate → Retain, revise, or discard)*
  Improves the repository's instructions, structure, discovery paths, and checks so future sessions make better calls — and removes rules that stop paying off.

These loops are ongoing responsibilities operating on different timescales, not separate agents or rigid sequential phases.

---

## 2. What actually happens in practice?

*Illustrative scenario:* Suppose you ask an agent to build a notification system supporting email, SMS, and push notifications. Email and SMS are already implemented; today's ticket asks for push notifications.

A conventional coding agent builds a third, standalone push notification subsystem. All three systems work. Every test passes. Yet the codebase now carries duplicated delivery, retry, and formatting logic that will slow down every future change.

A self-steering workflow behaves differently:

1. **Human assigns the task** — *"Add push notifications."*
2. **Agent reads repository guidance** — Checks existing code, architectural rules, and open branches before writing code.
3. **Agent discovers duplication** — Notices that email and SMS already implement closely related dispatch and retry logic.
4. **Architectural reassessment** — Evaluates whether a shared mechanism can cleanly support push, or whether lifecycles and failure domains differ enough that keeping them separate is actually safer (avoiding *bad consolidation*).
5. **Independent review** — Uses a fresh context to check assumptions and test whether consolidation would violate invariants or create a brittle abstraction.
6. **Isolated experiment** — Prototypes the shared notification path in a separate git worktree without disturbing the main workspace.
7. **Plan revision, if justified** — Extends and reuses the shared code instead of building a third subsystem, backed by verification.
8. **Decision trace** — Leaves a brief note in the issue or PR capturing what triggered the pause, what alternatives were weighed, and what evidence settled the call.

The important point is that the human never explicitly told the agent to reconsider the architecture. The surrounding workflow made checking for structural drift part of doing the job.

---

## 3. Mapping the idea to existing coding-agent tools

Most of the machinery needed for self-steering workflows already exists in current coding-agent setups:

| Mechanism | Purpose |
|---|---|
| `AGENTS.md` / `CLAUDE.md` | Durable repository rules, invariants, and architectural boundaries |
| Skills / reusable workflows | Repeatable investigation, consolidation, and verification procedures |
| Subagents / fresh contexts | Independent architectural and verification reviews without anchoring bias |
| Git worktrees | Isolated environments for testing alternative designs safely |
| Tests, CI, and external oracles | Objective correctness checks, including negative controls |
| Git history and branches | Discovering prior implementations and reusable work |
| Issues, PRs, and decision traces | Lightweight engineering memory and human legibility |
| Permissions and integration gates | Hard limits on autonomous scope and blast radius |

### Illustrative `AGENTS.md` example

Below is a simplified example of how these principles can be expressed in repository instructions. It is an illustration, not boilerplate to copy blindly — rules should be added only when observed failures justify their cost, and pruned once they stop helping.

```markdown
Before implementing a task, check whether existing code or open branches already solve part of the problem.

If you encounter architectural duplication, repeated workarounds, or growing special cases:
- Pause and reassess the current technical plan, even if tests are passing.
- Investigate simpler alternatives, and consider whether lifecycles or failure domains genuinely align before consolidating.
- Prototype consequential changes in an isolated worktree.
- Run an independent review in a fresh context and verify against objective checks.
- Revise the technical plan when evidence supports a better path.

Boundaries:
- Do not relax product requirements, correctness guarantees, security constraints, or acceptance criteria without human approval.
- Keep autonomous pivots reversible and internal to module boundaries.

Record a brief decision trace in the issue or PR whenever a reassessment changes the plan.
```

---

## 4. How the system learns over time

Suppose an agent makes a mistake today because it fails to discover an existing authentication module and builds a duplicate helper instead. A human catches it in review.

Rather than only fixing the pull request, the team asks *why* the miss happened. Was the existing module poorly named or undocumented? Did repository layout hide it? Did the discovery workflow miss the right directory? Fixing that root cause turns a one-off correction into a durable improvement:

1. **Session 1** — Agent misses existing code and introduces duplication; human intervenes.
2. **Persistent repository improvement** — Team improves layout, documentation, discovery checks, or instructions.
3. **Session 2** — Same unchanged AI model runs in a better engineering environment.
4. **Sessions 3, 4, 5…** — Previously observed blind spots stop recurring as experience accumulates.

The model itself does not need to remember earlier conversations. **The repository becomes the system's long-term engineering memory.**

Two constraints keep this loop healthy:

- **Learning must be subtractive as well as additive.** Every rule competes for context and attention (*procedural debt*). Delete or simplify instructions that stop paying for themselves — especially as newer models handle those checks natively.
- **Today, the learning loop is mostly human-led.** Process changes carry risks of overfitting and drift, so edits to instructions and workflows should go through the same team review discipline as code changes.

---

## 5. Has this been demonstrated?

The [technical essay](./self-steering-software-engineering.md) opens with a real example from building an incremental SQL engine.

Guided by repository rules that made architectural reassessment part of the job, a coding agent paused on a green build, inspected the codebase and earlier branches, launched independent architectural and verification reviews in fresh contexts, and tested composing existing components in an isolated checkout. It verified the combined SQL path against PostgreSQL, an independent reference engine, handwritten expected results, and a deliberately broken query to confirm the checker could still fail.

The result: roughly 20 lines of test harness and **zero new production code** to prove the consolidated path.

That shows bounded strategic reassessment can work in a real codebase for modest overhead. It is an early proof of concept — not proof that long-horizon unattended autonomy or automated self-improvement works reliably over time.

---

## 6. Conventional vs. self-steering at a glance

| Conventional coding agent | Self-steering engineering system |
|---|---|
| Executes the assigned plan | Reconsiders the technical plan when evidence warrants it |
| Reacts to failing tests | Investigates structural drift even when CI is green |
| Optimizes local implementation | Also reassesses system structure and reuse |
| Completes every planned component | Can prove planned work is unnecessary |
| Learns only within a single session | Preserves lessons in the repository across sessions |
| Relies on humans to spot duplication | Surfaces structural issues before they harden |

Humans still own product direction, binding requirements, security boundaries, risk tolerance, and hard-to-reverse commitments. The goal is not to remove engineers from the loop, but to build an engineering environment that exercises better technical judgment — so each completed milestone leaves behind both better software and a better system for building the next one.

---

## Go deeper

- **[Self-steering software engineering](./self-steering-software-engineering.md)** — The full technical essay (~2,400 words), covering authority boundaries, verification limits, transfer testing, procedural debt, and measuring engineering value.
- **[The Green Build](./the-green-build.md)** ([EPUB](./the-green-build.epub)) — A business novel (~14,200 words) exploring what happens when an organization tries to adopt these ideas in practice.
