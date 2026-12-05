# How Self-Steering Software Engineering Works

Self-steering software engineering treats a coding agent as part of an engineering system that can question its own technical plan, test simpler paths, and improve its workflow over time.

A conventional coding agent asks:

> How do I implement what I've been asked to build?

A self-steering system also asks:

> Does existing code already solve part of this? Should the technical plan change before unnecessary complexity hardens? How do we avoid the same blind spot next time?

There is no framework or agent to install. The approach works with existing coding agents (Claude Code, Codex, Copilot) by changing the repository and workflow around them, without retraining the model.

## 1. Three concurrent feedback loops

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

Feedback operates across three concurrent loops:

- **Inner loop (Execution):** *Implement → Test → Review → Correct → Integrate.* Writes code for the current task, runs checks, and integrates changes. Modern coding agents are fast here when local builds, tests, and logs are easy to run and inspect and verification stays independent of the implementation.
- **Outer loop (Strategy):** *Observe → Reassess → Investigate → Adapt → Continue.* Questions whether the current technical plan is still right, even when CI is green, and tests better approaches before complexity hardens.
- **Learning loop (Capability):** *Observe → Hypothesize → Experiment → Evaluate → Retain, revise, or discard.* Improves repository instructions, layout, discovery paths, and checks so future sessions make better calls, and removes rules that stop paying off.

These loops are ongoing responsibilities across different timescales, not separate agents or sequential phases.

## 2. A walkthrough in practice

Suppose a codebase already supports email and SMS notifications, and today's ticket asks for push notifications.

A conventional coding agent builds a standalone push subsystem. All three systems work and every test passes, yet the codebase now carries duplicated delivery, retry, and formatting logic.

A self-steering workflow behaves differently:

1. **Task assigned.** A human asks for push notifications.
2. **Context check.** Before writing code, the agent reads repository rules, existing notification code, and open branches.
3. **Duplication spotted.** It finds closely related dispatch and retry logic across email and SMS.
4. **Reassessment.** It compares concrete options (extending a shared mechanism, extracting a small helper, or keeping push separate) and checks whether lifecycles and failure domains align, avoiding *bad consolidation*.
5. **Isolated test.** The agent prototypes the shared path in a separate git worktree without disturbing the main checkout.
6. **Independent review.** A fresh context reviews the prototype to check invariants and flag brittle abstractions.
7. **Plan revision.** If the evidence holds up, it extends the shared code instead of adding a third subsystem.
8. **Decision trace.** It records a brief note in the issue or PR explaining what triggered the pause, what alternatives were weighed, and what settled the call.

The human never asked for a refactor. Checking for structural drift was part of the workflow.

An example PR decision trace for that change might look like this:

```text
Trigger: Email and SMS duplicate retry and formatting logic.
Alternatives: Standalone push subsystem vs. shared delivery mechanism.
Evidence: Worktree prototype passes existing tests and preserves provider-specific failure isolation.
Decision: Extend the shared delivery mechanism.
Cost: 8 minutes of investigation and review.
Learning: No new repository rule needed; existing discovery guidance worked.
```

### Who triggers the outer loop?

The simplest setup uses no external orchestrator, watcher agent, or daemon. Guided by repository instructions, the primary agent watches for structural signals during normal work and runs a lightweight reassessment check when something looks off.

Because the implementing agent can still develop tunnel vision and miss structural signals, teams can add simple automated checks when misses recur: duplicate-code detectors, module-boundary linters, or overlapping-branch checks. Static tools only catch obvious structural overlap, so subtler misses still surface through human review, periodic milestone checks, or independent reviews and feed the learning loop. Reserve multi-worktree prototyping for higher-stakes choices that objective checks can settle; comparing several AI-generated designs without a clear test rarely justifies the extra cost.

## 3. Mapping the idea to existing tools

Most of the required mechanisms already exist in current coding-agent setups:

| Mechanism | Purpose |
|---|---|
| Local dev and test environment | Fast local builds, runnable tests, and inspectable logs or state |
| `AGENTS.md` / `CLAUDE.md` | Repository rules, invariants, and authority boundaries |
| Skills / reusable workflows | Repeatable investigation, consolidation, and verification procedures |
| Subagents / fresh contexts | Independent architectural and verification reviews that reduce (though do not eliminate) anchoring bias |
| Git worktrees | Isolated checkouts for testing alternative designs safely |
| Tests, linters, CI, and external oracles | Independent correctness checks (locked tests, negative controls) and automated structural checks |
| Git history and branches | Finding prior implementations and reusable work |
| Issues, PRs, and decision traces | Lightweight engineering record and human legibility |
| Permissions and integration gates | Hard limits on autonomous scope and blast radius |

Keep guidance and enforcement distinct. Repository instructions and skills shape judgment, but they are advisory and can be missed during long sessions, context compaction, or parallel runs. Hard constraints belong in enforceable tooling: permissions, automated tests, and merge gates.

### A minimal repository setup

No special folder structure is required. Start with repository instructions, existing tests, and PR or issue threads for decision traces, and add extra files only when recurring misses justify maintaining them:

```text
my-project/
├── AGENTS.md              # Operating principles, invariants, and authority boundaries
├── src/                   # Production code
├── tests/                 # Executable correctness guarantees and checks
│
│   # Optional: add only when recurring failures justify maintenance cost
├── skills/
│   ├── reassess.md        # Reusable workflow for investigating plan changes
│   └── verify.md          # Independent verification checklist or oracle run
└── docs/
    └── architecture.md    # Concise map of existing mechanisms and invariants
```

### Example `AGENTS.md`

This is an example, not boilerplate to copy wholesale. Add rules only when observed failures justify their cost, and delete them once they stop helping.

```markdown
Before implementing a task, check whether existing code or open branches already solve part of the problem.

If you encounter architectural duplication, repeated workarounds, or growing special cases:
- Pause and reassess the current technical plan, even if tests are passing.
- Start with a cheap check. Escalate to isolated worktree experiments and independent reviews only when the potential benefit justifies the cost.
- Check whether lifecycles and failure domains align before consolidating; if no better alternative emerges, continue the original plan.
- Verify consequential changes against objective checks before adopting them.

Boundaries:
- Do not relax product requirements, correctness guarantees, security constraints, or acceptance criteria without human approval.
- Keep autonomous pivots reversible and internal to module boundaries.

Record a brief decision trace in the issue or PR whenever a reassessment changes the plan.
```

### Keep steering when sessions end

The notification example is small enough for one session. Now suppose push notifications are part of a larger milestone and the agent's session ends before integration. A second agent needs more than the decision trace: it needs to know which outcome was authorized, which guarantees still apply, which changes are integrated, what work is in flight, who owns it, and the next useful action.

Keep that state in the existing issue or project record, linking to the applicable contracts, commits, PRs and checks. Reconcile the record with the actual repository on resumption. Do not assume that a lost session means another worker has stopped; establish ownership before editing or integrating overlapping work. Finishing one task is not the same as meeting the outcome's acceptance conditions.

For a consequential technical reassessment, write the question, baseline, alternatives, finite budget and decision rule before running the experiment. For instance, the shared notification path must preserve provider-specific failure isolation and existing retry guarantees. If the budget runs out, keep the known-good approach where possible, record what remains uncertain and continue other ready authorized work. Do not relax acceptance to finish the milestone. Authority to change an internal plan is not authority to revise public commitments, assurance rules, merge or release.

This is the outcome-continuity mechanism developed in the [AASE core](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/methodology/README.md). It does not require a scheduler, dedicated supervisor agent or another tracker. Resumption still depends on the capabilities of the actual client.

### When the finding changes the question

Suppose discovery wanted push notifications because customers were missing time-sensitive messages. The agent finds that an existing notification mechanism can satisfy the requirement, but also notices that the underlying evidence points to delayed dispatch rather than a missing delivery channel. The first finding may justify an internal design change; the second challenges the proposed product solution.

Give the product owner the evidence, its uncertainty, the alternative worth investigating and the decision needed. The agent does not drop an accepted requirement on that basis alone. If the owner revises the hypothesis or authorizes a narrower outcome, reconcile the affected work and independent acceptance checks. If the decision remains unresolved, hold only dependent work. Verify the implementation under its actual contract; assessing whether fewer customers miss messages requires separate outcome evidence.

[Adaptive Value Creation](https://github.com/grove/adaptive-value-creation/blob/main/how-it-works.md) explores this exchange of intent, evidence and decision authority between disciplines. It also considers cases where several individually successful changes compete for the same evaluation capacity. More engineering output is not always a reason to increase concurrent delivery.

## 4. How the system learns over time

Suppose an agent misses an existing authentication module and writes a duplicate helper, and a human catches it in review. Rather than only fixing the PR, the team treats the miss as a hypothesis about the repository environment:

1. **Observe the miss.** Record what the agent failed to find or reconsider.
2. **Diagnose the cause.** Was the module poorly named or undocumented? Did repository layout hide it? Did discovery skip the right directory?
3. **Change the environment.** Improve layout, documentation, discovery checks, or instructions.
4. **Test for transfer.** Run the same unchanged model on a different, comparable task where nobody hints at the structural problem.
5. **Retain, revise, or remove.** Keep the change only if behavior improves without inflating cost or triggering unnecessary audits; otherwise revise or delete it.

The model does not need to remember earlier conversations; the repository holds the engineering memory. Testing for transfer separates real improvement from rule accumulation.

Every rule costs context and attention (*procedural debt*), so learning has to be subtractive as well as additive. Formal experiments rarely pay off for small edits. Instead, replay a handful of saved tasks during model upgrades or larger workflow changes, disable individual rules, and delete any whose removal makes no difference. Today this loop is mostly human-led: edits to instructions and workflows carry risks of overfitting and drift, so they belong under the same review discipline as code changes.

### Introduce one improvement, not a framework

If you want to try self-steering on an existing project, choose an ordinary change or recent human correction. Ask your coding agent to examine the project's instructions, existing checks and decision records. Let it propose the smallest local change that could help with the observed difficulty, or explain why the current setup is adequate.

Review the change, keep it in the project's normal entry instructions or tooling, and try another comparable task in a fresh session. Request only the work, not the desired diagnosis or the self-steering method. Check whether the relevant behavior occurred, whether routine work became slower, and whether the same acceptance and authority were preserved. If the client cannot start an independent session, record that limitation rather than claiming transfer. The [AASE adoption guide](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/adoption/README.md) offers a more detailed prompt and verification procedure.

### Use an existing pattern where it fits

The [Patterns of Compounding Engineering](https://grove.github.io/patterns-of-compounding-engineering/)
field guide has small practices for recurring problems. Try
[differential verification](https://grove.github.io/patterns-of-compounding-engineering/patterns/differential-verification.html)
when comparing alternative implementations, [verified retrieval](https://grove.github.io/patterns-of-compounding-engineering/patterns/verified-retrieval.html)
when a successor misses a qualification, or
[retire the workaround](https://grove.github.io/patterns-of-compounding-engineering/patterns/retire-the-workaround.html)
when a rule no longer serves its purpose. Choose the one that resolves the
observed difficulty; none requires another agent or mandatory workflow.

## 5. A real example

The [technical essay](./self-steering-software-engineering.md) opens with a real case from building an incremental SQL engine.

Guided by repository rules that made architectural checks part of the job, a coding agent paused on a green build, inspected the codebase and earlier branches, ran independent architectural and verification reviews in fresh contexts, and tested composing existing components in an isolated checkout. It verified the combined SQL path against PostgreSQL, an independent reference engine, handwritten expected results, and a deliberately broken query to confirm the checker could still fail.

It proved the consolidated path with about 20 lines of test harness and no new production code.

That shows bounded reassessment can work in a real codebase for modest overhead. It does not prove unattended long-horizon autonomy or reliable automated self-improvement.

## 6. Conventional vs. self-steering workflows

Modern coding agents already spot duplication, question an approach, or reuse earlier work occasionally. Self-steering tries to make that judgment routine, verifiable, and cumulative:

| Conventional agentic workflow | Self-steering engineering system |
|---|---|
| Follows the assigned plan by default | Reassesses the technical plan when structural signals warrant it |
| Reacts mostly to failing tests | Investigates structural drift even when CI is green |
| Optimizes local implementation | Weighs implementation speed against system structure and reuse |
| Builds every planned component | Can prove planned work is unnecessary |
| Leaves lessons inside a single session | Preserves validated lessons in the repository across sessions |
| Catches duplication ad hoc or in review | Surfaces overlap early and verifies alternatives before pivoting |

Humans still own product direction, binding requirements, security boundaries, risk limits, and hard-to-reverse commitments.

## Go deeper

- **[Self-steering software engineering](./self-steering-software-engineering.md)** — The full technical essay (~2,400 words) on authority boundaries, verification limits, transfer testing, procedural debt, and measuring engineering value.
- **[The Green Build](./the-green-build.md)** ([EPUB](./the-green-build.epub)) — A business novel (~14,200 words) about what happens when an organization adopts these ideas at scale.
