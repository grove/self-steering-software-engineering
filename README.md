# Self-Steering Software Engineering

Coding agents can finish tickets, pass tests, and keep CI green while still duplicating subsystems and making a codebase harder to change. Passing tests shows that an implementation works; it cannot show that the implementation was worth writing.

**Self-steering software engineering** asks how an engineering system can notice when its current plan should change, prove a better path, and improve that judgment over time. The lever is the environment around the model: repository layout, context discovery, verification harnesses, authority boundaries, and decision records.

This repository contains three texts exploring the idea (no code or framework to install):

- **[How it works in practice](./how-it-works.md)** — a ~6-minute practical overview (~1,500 words) with an everyday walkthrough, tool mapping, and an illustrative `AGENTS.md` example
- **[Self-steering software engineering](./self-steering-software-engineering.md)** — a ~10-minute technical essay (~2,400 words)
- **[The Green Build](./the-green-build.md)** ([EPUB](./the-green-build.epub)) — a ~1-hour business novel (~14,200 words)

## How the idea works

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

The idea splits engineering feedback into three concurrent loops—ongoing responsibilities running in parallel across different timescales, rather than sequential phases or separate agent roles:

| Loop | Core question | What it does in practice | What improves |
|---|---|---|---|
| **Inner (Execution)** | Are we building this right? | Writes code for the assigned task, runs tests, addresses review comments, and merges. Coding agents already make this fast. | The software |
| **Outer (Strategy)** | Is there a better approach? | Fires mid-milestone, even when CI is green, when duplication, workarounds, or new findings show the plan is drifting. Tests a simpler path or reuses existing code in isolation before changing course. | The plan and architecture |
| **Learning (Capability)** | How do we make better calls next time? | Turns surprises, rework, and human course corrections into changes to the environment around the model (repo layout, discovery, checks), and deletes rules that stop paying for themselves. | The engineering system (model weights stay unchanged) |

Coding agents have made the **inner loop** much faster, so an unexamined plan can now accumulate duplicate subsystems and avoidable complexity in days instead of months. The **outer loop** catches structural drift before it hardens, and the **learning loop** improves the workflow over time, including pruning rules that become dead weight as models get better.

Humans still set product goals, binding constraints, risk limits, and hard-to-reverse commitments. Autonomous changes stay bounded, reversible, and backed by independent verification.

## A concrete example

While building an incremental SQL engine, a coding agent paused on a green build before starting its next planned task. Guided by repository rules that made architectural checks part of the job, it inspected open branches, found overlapping implementations, and tested whether existing work could be composed instead of building another subsystem.

In an isolated checkout, it wrote about 20 lines of test harness (and no production code) and verified the combined SQL path against PostgreSQL, an independent reference engine, handwritten expected results, and a deliberately broken query to confirm the checker could still fail.

## What to read

### The practical overview

[**How Self-Steering Software Engineering Works**](./how-it-works.md) *(~1,500 words · ~6-minute read)*

A quick, concrete guide to how the idea looks in day-to-day agentic coding:

- Step-by-step walkthrough using an everyday notification-system scenario
- How the concepts map to existing tools (`AGENTS.md`, skills, subagents, git worktrees, CI, decision traces)
- An illustrative `AGENTS.md` example and how the repository acts as long-term memory
- Side-by-side comparison of conventional vs. self-steering workflows

### The technical essay

[**Self-steering software engineering — From autonomous coding to engineering judgment**](./self-steering-software-engineering.md) *(~2,400 words · ~10-minute read)*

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

## Discussion

Criticism, counterexamples, field experience, and alternative approaches are welcome in [GitHub Issues](https://github.com/grove/self-steering-software-engineering/issues).

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
