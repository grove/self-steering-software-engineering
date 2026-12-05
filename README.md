# Self-Steering Software Engineering

Coding agents can finish tickets, pass tests, and keep CI green while still duplicating subsystems and making a codebase harder to change. Passing tests supports particular claims about an implementation; it cannot establish untested behavior or show that the implementation was worth writing.

**Self-steering software engineering** asks how an engineering system can notice when its current plan should change, prove a better path, and improve that judgment over time. The lever is the environment around the model: repository layout, context discovery, verification harnesses, authority boundaries, and decision records.

This repository contains three texts exploring the idea (no code or framework to install):

- **[How it works in practice](./how-it-works.md)** — a practical overview
- **[Self-steering software engineering](./self-steering-software-engineering.md)** — a technical essay
- **[The Green Build](./the-green-build.md)** ([EPUB](./the-green-build.epub)) — a ~1-hour business novel (~14,200 words)

## How the idea works

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

Engineering feedback runs across three concurrent loops: ongoing responsibilities on different timescales, not sequential phases or separate agent roles.

| Loop | Core question | What it does in practice | What improves |
|---|---|---|---|
| **Inner (Execution)** | Are we building this right? | Implements an authorized increment, runs applicable checks, addresses review findings, and integrates only within delegated authority. | The software |
| **Outer (Strategy)** | Is there a better approach? | Fires mid-milestone, even when CI is green, when structural signals or new findings show the plan is drifting. Compares options (including leaving code separate) and tests simpler paths in isolation before changing course. | The plan and architecture |
| **Learning (Capability)** | How do we make better calls next time? | Turns surprises, rework, and human course corrections into changes to the environment around the model (repo layout, discovery, checks), and deletes rules that stop paying for themselves. | The engineering system (model weights stay unchanged) |

Coding agents have made the inner loop much faster, so an unexamined plan can accumulate duplicate subsystems and avoidable complexity in days instead of months. The outer loop catches structural drift before it hardens, and the learning loop improves the workflow over time, including deleting rules that become dead weight as models improve.

Humans still set product goals, binding constraints, risk limits, and hard-to-reverse commitments. Autonomous changes stay bounded, reversible, and backed by independent verification.

## A concrete example

While building an incremental SQL engine, a coding agent paused on a green build before starting its next planned task. Guided by repository rules that made architectural checks part of the job, it inspected open branches, found overlapping implementations, and tested whether existing work could be composed instead of building another subsystem.

In an isolated checkout, it wrote about 20 lines of test harness (and no production code) and verified the combined SQL path against PostgreSQL, an independent reference engine, handwritten expected results, and a deliberately broken query to confirm the checker could still fail.

## What to read

### The practical overview

[**How Self-Steering Software Engineering Works**](./how-it-works.md) *(Practical overview)*

Shows how the idea applies to current coding agents:

- Step-by-step walkthrough using a notification-system scenario
- Mapping to existing tools (`AGENTS.md`, skills, subagents, git worktrees, CI, decision traces)
- A minimal repository setup, an example `AGENTS.md`, and the empirical learning loop
- Comparison of conventional and self-steering workflows

### The technical essay

[**Self-steering software engineering — From autonomous coding to engineering judgment**](./self-steering-software-engineering.md) *(Technical essay)*

Develops the framework starting from the SQL engine example:

- Reassessing architecture during green-CI progress
- Drawing authority boundaries and limiting blast radius
- Using external oracles and independent checks (and where they fall short)
- Testing whether process changes actually transfer to new tasks
- Pruning *procedural debt* as models improve
- Measuring verified outcomes and complexity instead of PR volume

### The business novel

[**The Green Build**](./the-green-build.md) · [**EPUB edition**](./the-green-build.epub) *(~14,200 words · 28 chapters + afterword · ~1-hour read)*

Inspired by *The Phoenix Project*, this story follows CTO Elin Strand and her team at Northstar Systems over 18 months. Agent adoption has pushed throughput up 340% and test coverage to 94%, every build is green, and their biggest customer has just suspended deployment. The novel shows what goes wrong when a team tries to build engineering judgment into its workflow: unwritten requirements, conflicting parallel changes, misleading benchmarks, rule bloat, and engineers losing touch with the system they approve.

## Status and open questions

This is an early research direction, not a validated methodology. The SQL engine example shows that bounded reassessment can work in one real case; *The Green Build* is fiction used to examine failure modes. Neither proves reliable unattended autonomy, sustained learning, or long-term economic payoff.

Open questions:

- When does autonomous reassessment create more value than it costs?
- How can engineering judgment transfer to unfamiliar tasks rather than overfit to past mistakes?
- Which capabilities belong in the repository and tooling vs. the model?
- How can teams preserve engineers' understanding of a system while delegating more work?
- How can accumulated experience stay useful without turning into procedural debt?

## Related work

[Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) (AASE) is a complementary reference methodology for accountable delivery, recoverable outcomes, bounded adaptation and project-native adoption. Its [adoption guide](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/adoption/README.md) provides a practical way to introduce one justified improvement and see whether a fresh agent discovers it unaided. Self-steering concentrates on the judgment that changes the technical direction, including when that judgment is worth delegating. Its execution, strategy and capability loops correspond to AASE's delivery, adaptation and learning responsibilities. The [AASE core](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/methodology/README.md) defines obligations only for its explicitly adopted scope; neither text grants authority to integrate or change commitments.

[Compounding Engineering](https://grove.github.io/compounding-engineering/foundations.html) asks a further economic question: can an improvement to engineering make a different capability easier to develop? Its [second-capability pilot](https://github.com/grove/engineering-that-compounds/blob/main/research/second-capability.md) and AASE's [evaluation protocol](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/research/README.md) offer complementary starting points for testing the learning loop. These are proposed research directions, not evidence of combined effectiveness. None is a dependency or required reading for using the three loops.

[Adaptive Value Creation](https://github.com/grove/adaptive-value-creation) examines how independently adaptive disciplines coordinate around shared outcomes when their capabilities change at different rates. It complements self-steering at the boundary between technical judgment and product, operational and organizational decisions. Engineering can surface evidence that changes what should be built; the responsible decision owners determine whether the commitment changes. Neither successful implementation nor technical reassessment alone proves customer value.

The [shared vocabulary and conceptual map](https://grove.github.io/compounding-engineering/start/compounding-organizations.html#shared-vocabulary) explains the different claims about engineering, customer value, capability and human learning.

## Discussion

Criticism, counterexamples, field experience, and alternative approaches are welcome in [GitHub Issues](https://github.com/grove/self-steering-software-engineering/issues).

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
