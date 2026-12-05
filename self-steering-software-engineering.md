# Self-steering software engineering

*From autonomous coding to engineering judgment*

## Beyond autonomous coding

While building an incremental SQL engine, a coding agent paused before starting its next planned task. All existing checks were green, and the obvious move was to keep writing code. The task prompt asked only for the next runnable increment; it mentioned no duplication, requested no refactor, and named no review workflow.

Instead, guided by repository rules that made architectural reassessment part of the job, the agent inspected the codebase and open branches, noticed overlapping runtime implementations alongside a growing set of query-specific special cases, and stopped to check whether the work could be consolidated.

Before proposing an answer, it launched separate architectural and verification reviews in fresh contexts. Those reviews surfaced archived work from earlier branches that already solved the missing query projection and resource-bound controls, allowing the agent to shift trajectory in a few minutes of overlapping specialist runs. A follow-up experiment composed those existing branches in an isolated checkout with no new production code—only about twenty lines of test harness—and verified the end-to-end SQL path against PostgreSQL, an independent reference implementation, and handwritten expected results, alongside a deliberately broken query to confirm the checker could still fail. Altogether, the reassessment, isolated builds, and independent review were a modest price to avoid writing and maintaining a duplicate subsystem.

Experienced engineers make calls like this all the time. Halfway through a milestone, they notice that planned work is redundant, that an existing mechanism can carry a broader load, or that an early design choice is making follow-up work harder than it needs to be. With coding agents today, developers still carry most of that judgment themselves. An agent can finish every ticket cleanly, pass every test, and still leave behind software that is needlessly complicated.

Self-steering software engineering shifts more of that technical judgment into the **engineering system** around the model: its repository instructions, reusable workflows, context discovery, verification harnesses, and durable decision records. Within clear boundaries, the system becomes responsible for noticing when its trajectory can improve and proving the case for changing course.

If an engineering system can make that call once, what would it take for it to learn to make such calls earlier, more reliably, and at lower cost?

## Three feedback loops

Software engineering depends on feedback at three levels, each corresponding to a different kind of responsibility:

| Loop | Core question | What improves |
|---|---|---|
| Inner | Are we building it right? | Software |
| Outer | Is there a better approach? | Engineering strategy |
| Learning | How do we get better at engineering? | Engineering capability |

This mirrors Chris Argyris and Donald Schön's distinction between single-loop, double-loop, and deutero-learning, except here the three loops run concurrently across different timescales. They describe responsibilities, not fixed phases or dedicated agent roles.

### The inner loop: execution

*Implement → Test → Review → Correct → Integrate*

Modern coding agents are already capable here, provided they can run local builds, execute tests, and inspect logs or state directly, and provided verification stays independent enough that an agent cannot weaken tests to match its own code.

The weakness shows up across a sequence of tasks. Suppose an agent builds three related features in a row. Each works and passes its tests, yet each adds another variation of the same mechanism when a single shared implementation would handle all three with far less complexity. Nothing in the ordinary build-and-test cycle catches that.

Tests can establish properties of an implementation. They cannot establish that the implementation was worth creating.

### The outer loop: strategy

*Observe → Reassess → Investigate → Adapt → Continue*

Real code teaches you things the initial plan could not predict. Adding a third shape-specific branch for the same operation, discovering that locally passing changes refuse to compose, or hitting a resource limit that invalidates an early design assumption are all signals that the trajectory itself needs attention.

A self-steering system has to act on those signals during smooth, green-CI progress as well as after failures—reordering work, reusing existing code, or dropping planned components before unnecessary complexity hardens.

### The learning loop: capability

*Observe → Hypothesize → Experiment → Evaluate → Retain, revise, or discard*

Spotting overlapping code once and consolidating it is an outer-loop win. Recognizing the pattern earlier next time—or structuring the repository so the overlap never starts—belongs to the learning loop.

This loop improves the surrounding engineering system rather than the model weights—refining how work is decomposed, discovered, and verified so the underlying AI model can stay completely unchanged while the system around it becomes more effective.

## Delegating engineering judgment

A development plan only captures what was known when someone wrote it. Once work starts, assumptions go stale. An agent forced to follow the original plan has to stop and wait for human direction even when the code in front of it points to a simpler route.

Within its delegated authority, a self-steering system needs room to reconsider internal architecture, implementation order, work decomposition, and coordination. Product requirements, correctness guarantees, acceptance criteria, security boundaries, and resource limits remain binding. An agent can find a simpler way to satisfy a correctness guarantee; it cannot waive the guarantee because meeting it is hard.

In practice, that boundary has a sharp catch: binding constraints only protect what was actually written down. A consolidated module can pass every functional test while violating an unwritten expectation about tail latency, failure isolation, or how an on-call engineer debugs it. Pushing more judgment onto the system therefore pushes the bottleneck toward specification quality—and because a team can never articulate every tacit constraint up front, safety also depends on **bounding the blast radius** of what remains unwritten.

Workspace isolation, least-privilege permissions, resource caps, and independent integration gates enforce the hard limits, and changes to governing policies or assurance checks still require independent review. Beyond those mechanics, autonomous pivots are safest when they stay reversible and internal to module boundaries; durable formats, public contracts, cross-boundary trade-offs, and hard-to-reverse commitments still belong behind explicit human sign-off.

### Knowing when to reconsider

Reassessment costs time, tokens, and attention. An agent that second-guesses every task will spend its budget investigating alternatives instead of shipping software. Worse than wasted compute is *bad consolidation*: merging two implementations that look similar today even though they have different lifecycles or failure domains, trading harmless duplication for the wrong abstraction.

Signals like emerging duplication and proliferating one-off variants depend heavily on context. Duplication in a throwaway prototype is fine; duplication in a core execution engine deserves a closer look. Because repository instructions are easy to miss mid-task, teams can pair them with simple automated checks such as duplicate-code detectors, module-boundary linters, or overlapping-branch checks, keeping in mind that static tools only flag obvious structural overlap.

When a signal warrants a pause, compare a few concrete options, including leaving implementations separate. Investigation depth should scale with the stakes, uncertainty, and cost of a mistake. Start with cheap probes and narrow experiments; reserve multi-branch prototypes and deep investigations for high-stakes commitments that objective checks can settle, with explicit stopping conditions. A brief check that confirms the current plan is sound still pays for itself.

Self-steering also has clear economic boundaries. When a developer is actively working alongside an agent on a small task, a two-minute human course correction beats an expensive multi-agent investigation. Autonomous reassessment earns its keep over longer unattended horizons, parallel workstreams, and high-correctness codebases where unexamined architectural drift compounds faster than a human checks in.

### Reconsider what the architecture makes possible

The aim is not fewer duplicated lines. Suppose two supplier importers look
similar but evolve under different pricing rules and failure conditions. A
shared framework might reduce implementation work while making every subsequent
change require coordinated verification. Keeping small replaceable implementations
could be cheaper if a common contract and trustworthy comparison already exist.
Conversely, a shared invariant-enforcing core may be necessary when independent
implementations could violate the same business guarantee.

Compare the costs of isolating, understanding, verifying, operating and replacing
the alternatives, including the work of migration and maintaining a shared
boundary. Ask which routine changes could become independently delegable and
which exceptions still need a knowledgeable engineer. A prototype can test a
specific contract or failure condition, not establish long-term maintainability
by itself. [Software design after implementation scarcity](https://grove.github.io/software-that-improves-with-age/essays/software-design-after-implementation-scarcity.html)
develops the economic argument; [engineering by selection](https://grove.github.io/reimagining-software-engineering/essays/engineering-by-selection.html)
examines the cost of comparing alternatives. Retaining the baseline, discarding
unnecessary software or choosing a deliberately temporary implementation can be
a better result than consolidation, within the authorized outcome.

### Independent judgment and its limits

An agent that has already invested work in an approach tends to anchor on it. Independent architectural or verification specialists help surface unexamined assumptions—especially when they inspect the code and contracts before seeing a preferred solution.

Even independent agents have limits. Models from the same family reading the same context often share the same blind spots, so agreement between them proves little on its own. Where claims are empirically testable, stronger evidence has to do the work: executable prototypes, external correctness oracles, independently derived tests, unseen workloads chosen by a separate reviewer, and negative controls that prove the test harness can actually fail. In the SQL example above, that discipline paid off directly: independent reviewers caught a bug in the initial test harness's scale check and verified the consolidated design against fresh query compositions it had not been tuned for.

Yet external oracles only cover half of engineering judgment. A database engine can prove whether two query plans produce the same rows; no oracle can tell you whether merging two modules just created a brittle abstraction or shifted cognitive load onto future maintainers. Recognizing that divide matters. Use empirical oracles aggressively wherever correctness and resource bounds can be tested, and rely on reversibility, narrow scope, and human review where architectural taste and long-term maintainability remain irreducible judgment calls.

### Preserve the outcome across sessions

Self-steering over a milestone requires continuity as well as judgment. An agent may correctly abandon a redundant implementation, yet a successor may restart it if the decision, active ownership and remaining obligations are lost. A durable pointer to the accepted outcome, current integrated revision, in-flight work and next action allows another authorized worker to reconcile state before continuing. Conflicting ownership must be resolved before coupled work resumes; a terminated conversation does not itself prove that a worker has stopped.

[Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/methodology/README.md) develops this operating discipline in more detail, including decision authority over acceptance, integration and release. Its practical adoption mechanism tests whether a fresh session can discover local improvements from an ordinary task. These mechanisms complement the three loops rather than introducing a fourth responsibility or making continuous execution a property of documentation alone.

### Where technical steering meets other decisions

The outer loop can encounter evidence that invalidates a premise of the authorized outcome rather than just the technical plan. A cheaper design is not permission to change what was promised; a technical discovery may nevertheless make a previously rejected product option worth investigating. Return material findings, affected commitments, uncertainty and alternatives to the relevant decision owner. When the owner changes the commitment, reconcile active work, acceptance and stale evidence before continuing. Ordinary internal choices remain delegated.

[Adaptive Value Creation](https://github.com/grove/adaptive-value-creation/blob/main/adaptive-value-creation.md) examines how these feedback paths work across independently adaptive disciplines. Its counterpart to green-build structural drift is apparently healthy delivery throughput alongside a growing queue of unevaluated hypotheses or conflicting exposures. If verification, release or evaluation capacity is the constraint, prefer reducing or sequencing dependent work to producing more candidates. Engineering can pursue unrelated authorized work. Decisions about shared exposure, product priorities or organizational investment belong to their respective owners, not to a new engineering super-agent.

## Learning to engineer

Most projects already capture the raw material for a learning loop in their issues, pull requests, commit history, and verification logs. For a consequential reassessment, the record does not need a new governance form—just a brief decision trace in the existing issue or pull request noting what triggered the pause, which alternatives were weighed, what evidence settled the call and at what cost, and whether anything in the workflow should change.

Failed investigations and missed opportunities matter at least as much as wins because they expose blind spots that passing CI hides. And decision traces serve a second, equally urgent purpose: **human legibility**. Humans retain final authority over product direction, risk tolerance, and release sign-off, but if an autonomous system repeatedly reshapes architecture mid-milestone without leaving concise reasoning behind, reviewers quickly lose their mental model of the codebase and "final authority" degrades into rubber-stamping.

Human interventions are especially revealing. Whenever an engineer steps in to point out existing code an agent missed, the team has a concrete diagnostic question: Was the code undocumented? Did context discovery fail to surface it? Did the way work was split obscure the connection? People still own product goals, genuine ambiguity, and decisions outside delegated authority. The aim is to cut out avoidable technical steering while keeping escalation intact.

In a multi-engineer team, though, not every intervention reflects a clear-cut defect. Experienced engineers routinely disagree over whether a consolidation is cleaner or premature, or which trade-off best fits the roadmap. Turning every correction into a rule causes the system to overfit to whichever reviewer spoke last, encoding personal taste as conflicting policy. The learning loop should capture agreed team conventions and demonstrated failure modes—and leave genuine architectural disagreements with the team rather than burying them in repository instructions.

There is also an important difference in agency here. In the inner and outer loops, the engineering system itself acts. In the learning loop, much of the work today is still human-led: engineers read traces, adjust instructions, and curate skills. Automating that loop further is harder than automating coding: a system that rewrites its own operating rules runs straight into credit assignment, behavioral drift, and self-modification governance. Process changes need the same team review discipline as code changes.

### Keep the engineers able to steer

A repository can learn to catch an architectural mistake without its engineers
becoming better at recognizing the same mistake. As routine work is delegated,
make time for engineers to predict unfamiliar failure behavior, inspect a
counterexample and explain a consequential design trade-off. Choose cases
that exercise the actual judgment rather than asking people to repeat the
agent's rationale. A knowledgeable colleague can gradually withdraw support
as learners become able to investigate independently. Preserve the ability
to challenge the system and respond to surprises, not a requirement to
implement everything by hand.

[Implementation and understanding](https://grove.github.io/software-that-improves-with-age/essays/implementation-and-understanding.html)
and [How engineers become engineers](https://grove.github.io/engineering-that-compounds/essays/how-engineers-become-engineers.html)
develop this concern. The optional [reader review guide](https://github.com/grove/software-engineering-for-the-ai-age/blob/main/reader-review.md)
illustrates how human learning could be investigated separately from fresh-agent
performance. Neither kind of improvement substitutes for the other.

### Demonstrating improvement

Suppose an agent repeatedly overlooks chances to consolidate duplicate code, so you update its repository instructions or context-discovery workflow. How do you know the change helped?

The real test is **transfer**: better judgment on a *different*, comparable task where nobody hints at the structural problem or tells the agent to run a special check. You also have to watch for regressions. A rule that helps an agent catch duplication, only to trigger expensive architectural audits on routine bug fixes, has merely traded one flaw for another.

Testing transfer cleanly is hard in live software work. Real codebases rarely give you identical starting states for controlled A/B runs, architectural inflection points are infrequent, and agent runs vary stochastically. Running formal experiments on every small rule tweak would cost more than the engineering itself. In practice, validation means pairing targeted replay benchmarks—where fixed before-and-after comparisons are feasible—with longitudinal tracking on real work to verify that known blind spots stop recurring without inflating cost. Recorded lessons are hypotheses. Keep a change only while observed behavior backs it up.

The engineering process must itself be subject to engineering.

### Avoiding procedural debt

Every instruction competes for an agent's attention. Every specialist adds coordination overhead. Every check consumes time and compute. Reasonable fixes added one by one accumulate into *procedural debt*, leaving a workflow cluttered and slow.

Learning must therefore be subtractive as well as additive. Deleting an ineffective rule, merging overlapping skills, or making codebase structure easier to discover often beats adding another instruction. That matters even more as models improve. A prompt rule reminding an agent to search for existing parsers before writing a new one may help today and become dead weight, or an active hindrance, once a newer model checks the repository on its own. Model upgrades and large workflow revisions are good times to replay a handful of past tasks with individual rules disabled and delete any rule whose removal makes no difference.

## Measuring engineering value

An agent that proves a planned component is unnecessary writes less code, closes fewer tasks, and opens fewer pull requests while delivering more value than one that dutifully builds the wrong thing. Conventional output metrics score that contribution backwards.

Evaluation should measure outcomes against total cost: independently verified working functionality, resulting system complexity, and full resource spend including dead-end investigations, specialist runs, and coordination overhead. Over time, it should also track how often the system spots structural problems before a human intervenes and whether previously fixed blind spots return. The absence of human intervention proves little on its own; independent verification can still uncover defects that both the agent and the team missed.

A technically better approach can reduce complexity or engineering cost without improving the intended customer outcome. Distinguish those results from safe exposure and observed product value, and count downstream evaluation, decision and coordination effort when a claim crosses disciplines. The [AVC research propositions](https://github.com/grove/adaptive-value-creation/blob/main/adaptive-value-creation.md#7-testable-propositions) offer complementary tests of interface improvements. A local steering experiment remains useful without proving a wider organizational benefit.

## Cumulative engineering capability

Software projects accumulate code as they grow, while the engineers building them accumulate judgment. Some of that judgment survives in architecture, tests, and documentation. Most of it stays in people's heads.

A self-steering engineering system offers a way to preserve more of that experience in forms the project can actually reuse: discovering existing code before duplicating it, reassessing architecture before complexity hardens, and catching defects earlier. Most of the machinery for this already exists in current coding-agent setups. A single agent handles plenty of work well; extra specialists, reassessment workflows, and orchestration should be added only when observed failures justify their recurring cost.

As those capabilities mature, developers spend less time on tactical steering and more on defining objectives, setting architectural principles, making critical invariants explicit, and drawing the boundaries of autonomous work.

Accumulating reusable engineering judgment is not quite the same as compounding. Suppose the SQL comparison harness helps check more queries. That is a useful recurring return. If the same infrastructure subsequently makes it cheaper to develop a distinct capability for validating optimizer transformations, that would support a claim about capability inheritance, provided the adaptation, upkeep and assurance costs are counted. [Compounding Engineering](https://grove.github.io/compounding-engineering/foundations.html) develops this distinction and asks what valuable work has become feasible rather than merely faster. Its [proposed second-capability pilot](https://github.com/grove/engineering-that-compounds/blob/main/research/second-capability.md) complements the transfer tests above: a practice can transfer without making a different capability easier to build. Neither a retained artifact nor a single favorable second task establishes sustained compounding.

For now, cumulative engineering capability remains an ambition. The SQL engine example shows that autonomous strategic reassessment can work—and that independent verification can catch subtle flaws even inside the reassessment itself—for a real but bounded overhead. It does not prove unattended end-to-end autonomy, long-term economic payoff, or sustained improvement through experience. Whether an engineering system can learn to make those calls earlier, more reliably, and at lower cost without drowning in procedural debt remains an open question.

If it can, accumulated engineering experience becomes a durable asset of the codebase alongside its code, architecture, and tests. Each milestone can leave behind better software—and a better way of building it.
