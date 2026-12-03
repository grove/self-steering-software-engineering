# Self-Steering Software Engineering

*When software becomes easy to produce, engineering judgment becomes the scarce resource.*

Modern coding agents are already good at finishing tickets, passing tests, and keeping CI green. Yet a team can merge clean pull requests all quarter and still end up with duplicated subsystems, brittle abstractions, and software that is harder to change than it needed to be.

> *"Tests can establish properties of an implementation. They cannot establish that the implementation was worth creating."*

This repository explores **self-steering software engineering**: shifting more technical judgment into the engineering system around the model—its repository structure, context discovery, verification harnesses, boundaries, and decision records—and asking honestly where that works, where it breaks down, and what it costs.

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

---

## Two Ways to Read

Whether you prefer a tight technical essay or a story you can read on a flight, both works in this repository explore the same ideas from different angles.

### 1. The Essay — [*Self-steering software engineering*](./self-steering-software-engineering.md)
*~2,400 words · ~10-minute read*

A concise technical essay starting from a real incremental SQL engine experiment—where a coding agent paused on a green build, surfaced abandoned branches, and avoided building a duplicate subsystem—and unpacking what it would take for engineering systems to make calls like that earlier, more reliably, and at lower cost.

**Topics covered:**
- Moving beyond autonomous execution to strategic reassessment
- Delegating judgment within explicit constraints and blast-radius limits
- Independent verification, external oracles, and the limits of model agreement
- Learning loops, transfer testing, and avoiding *procedural debt*
- Why conventional output metrics score the best engineering decisions backwards

### 2. The Business Novel — [*The Green Build*](./the-green-build.md) ([EPUB](./the-green-build.epub))
*~14,200 words · 4 Acts, 28 Chapters + Afterword · ~1-hour read*

> *"Everything was working. Except the company."*

Inspired by *The Phoenix Project* and grounded in the essay above, *The Green Build* follows CTO Elin Strand and the engineers at Northstar Systems over eighteen months. Engineering throughput is up 340%, test coverage is 94%, every build is green—and their biggest customer has just suspended deployment with a six-week termination clause.

What unfolds isn't a neat transformation story. It's an honest field test of what happens when real teams try to turn autonomous coding into engineering judgment—running headfirst into unwritten failure-domain requirements, undisclosed commercial promises, colliding parallel changes, misleading benchmarks, bureaucratic rule bloat, stale advice, and the quiet danger of engineers losing their feel for the system they approve.

- **Read on GitHub:** [the-green-build.md](./the-green-build.md)
- **Read on an e-reader / tablet:** [the-green-build.epub](./the-green-build.epub)

---

## The Core Idea in One Table

Software engineering depends on three concurrent feedback loops operating across different timescales—responsibilities, not fixed phases or dedicated agent roles:

| Loop | Core Question | What Improves |
|---|---|---|
| **Inner (Execution)** | Are we building it right? | Software |
| **Outer (Strategy)** | Is there a better approach? | Engineering strategy |
| **Learning (Capability)** | How do we get better at engineering? | Engineering capability & environment |

Coding agents have made the inner loop dramatically faster. Without a stronger outer loop and a disciplined—often subtractive—learning loop, faster execution simply builds the wrong thing sooner.

---

## Where to Start

- **Short on time?** Start with [self-steering-software-engineering.md](./self-steering-software-engineering.md) for the complete argument in ten minutes.
- **Prefer a story?** Open [the-green-build.md](./the-green-build.md) or download [the-green-build.epub](./the-green-build.epub) for your e-reader.
- **Want the full picture?** Read the essay first, then see how its ideas hold up under deadlines, budgets, outages, and organizational friction in the novel.

---

## Repository Contents

| File | Description |
|---|---|
| [self-steering-software-engineering.md](./self-steering-software-engineering.md) | The original technical essay (*From autonomous coding to engineering judgment*) |
| [the-green-build.md](./the-green-build.md) | *The Green Build* — full novel manuscript in Markdown |
| [the-green-build.epub](./the-green-build.epub) | *The Green Build* — packaged EPUB edition for e-readers |
| [self-steering-loops.svg](./self-steering-loops.svg) | Overview diagram of the three concurrent feedback loops and guardrails |
| [LICENSE](./LICENSE) | Apache License 2.0 |

---

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
