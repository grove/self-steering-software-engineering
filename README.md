# Self-Steering Software Engineering

*When software becomes easy to produce, engineering judgment becomes the scarce resource.*

Modern coding agents can finish tickets, pass tests, and keep CI green—yet still leave behind duplicated subsystems, brittle abstractions, and software harder to change than it needed to be.

**Self-steering software engineering** explores how engineering systems can do more than help agents execute a plan reliably: they can recognize when the plan itself should change, and improve how they make that judgment over time. The focus is not just the agent or its harness, but the wider engineering environment around the model: repository structure, context discovery, verification, delegated authority, and accumulated experience.

> Tests can establish properties of an implementation. They cannot establish that the implementation was worth creating.

## Three concurrent feedback loops

![Self-Steering Software Engineering — Three Concurrent Feedback Loops](./self-steering-loops.svg)

| Loop | Core question | What improves |
|---|---|---|
| **Inner (Execution)** | Are we building it right? | The software |
| **Outer (Strategy)** | Is there a better approach? | The engineering trajectory |
| **Learning (Capability)** | How do we get better at engineering? | The engineering system |

These are concurrent responsibilities, not sequential phases or dedicated agent roles. Coding agents have accelerated the inner loop. Without a stronger outer loop and a disciplined—often subtractive—learning loop, faster execution simply builds the wrong thing sooner.

Self-steering is not unrestricted autonomy. Humans retain authority over objectives, critical constraints, risk tolerance, and irreversible commitments. Delegation should be bounded by evidence, reversible experiments, and independent verification.

## A motivating experiment

While building an incremental SQL engine, a coding agent paused on a green build, found overlapping implementations and earlier branch work, then tested whether existing code could be composed instead of recreating it. An isolated experiment added no production code and checked the result against PostgreSQL, an independent reference implementation, handwritten expectations, and negative controls. It demonstrates the feasibility of bounded strategic reassessment—not reliable unattended autonomy or long-term learning.

## Explore the ideas

### The technical essay

[**Self-steering software engineering — From autonomous coding to engineering judgment**](./self-steering-software-engineering.md)

*~2,400 words · ~10-minute read*

The essay develops the framework from the SQL engine experiment, covering strategic reassessment, delegated authority, independent evidence, learning and transfer, procedural debt, and measuring engineering outcomes rather than production volume.

### The business novel

[**The Green Build**](./the-green-build.md) · [EPUB edition](./the-green-build.epub)

*~14,200 words · 28 chapters + afterword · ~1-hour read*

> Everything was working. Except the company.

Inspired by *The Phoenix Project*, this fictional story follows CTO Elin Strand and her team as they try to turn autonomous coding into engineering judgment. It explores hidden requirements, conflicting decisions, misleading experiments, procedural debt, and the risk of engineers losing their understanding of the systems they approve. The novel is an imaginative exploration of the idea, not empirical evidence.

## What remains unproven

Self-steering software engineering is an emerging research direction, not a validated methodology. The SQL experiment shows that bounded autonomous reassessment can work in a real but limited case. It does not establish reliable unattended autonomy, sustained learning, or long-term economic benefit. The novel explores possibilities through fiction; its outcomes are not empirical evidence.

Open questions include:

- When does autonomous reassessment create more value than it costs?
- How can engineering judgment improve across unfamiliar tasks?
- Which capabilities belong in the environment rather than the model?
- How can teams preserve human understanding while delegating more work?
- How can accumulated experience stay useful without becoming procedural debt?

The engineering process must itself be subject to engineering.

## Discussion

Criticism, counterexamples, experimental results, and alternative approaches are welcome through [GitHub Issues](https://github.com/grove/self-steering-software-engineering/issues).

The ambition is to develop engineering environments that accumulate not only better software, but a better way of building it.

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
