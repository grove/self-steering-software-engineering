# THE GREEN BUILD

*When software becomes easy to produce, judgment becomes the scarce resource.*

**A business novel about AI, engineering judgment, and the cost of learning**

---

*Everything was working. Except the company.*

---

## Contents

- **Act I — The Productivity Trap**
  1. [All Green](#chapter-1--all-green)
  2. [The Parts Factory](#chapter-2--the-parts-factory)
  3. [The Work That Didn't Happen](#chapter-3--the-work-that-didnt-happen)
  4. [A Second Loop](#chapter-4--a-second-loop)
  5. [The Number on the Wall](#chapter-5--the-number-on-the-wall)
  6. [The Invisible Requirement](#chapter-6--the-invisible-requirement)
  7. [Six Weeks](#chapter-7--six-weeks)
- **Act II — The Autonomy Trap**
  8. [The Million-Euro Refactoring](#chapter-8--the-million-euro-refactoring)
  9. [The Two Architects](#chapter-9--the-two-architects)
  10. [Three Experts Agreeing](#chapter-10--three-experts-agreeing)
  11. [The Price of a Question](#chapter-11--the-price-of-a-question)
  12. [The Right to Be Wrong](#chapter-12--the-right-to-be-wrong)
  13. [The Woman with the Spreadsheet](#chapter-13--the-woman-with-the-spreadsheet)
  14. [The Pilot](#chapter-14--the-pilot)
- **Act III — The Learning Trap**
  15. [Institutional Memory](#chapter-15--institutional-memory)
  16. [The Experiment That Lied](#chapter-16--the-experiment-that-lied)
  17. [The Bureaucracy of Intelligence](#chapter-17--the-bureaucracy-of-intelligence)
  18. [Yesterday's Wisdom](#chapter-18--yesterdays-wisdom)
  19. [The Empty Chair](#chapter-19--the-empty-chair)
  20. [The Approval](#chapter-20--the-approval)
  21. [The Rollback](#chapter-21--the-rollback)
- **Act IV — The Engineering System**
  22. [A Smaller Claim](#chapter-22--a-smaller-claim)
  23. [The Fire Drill](#chapter-23--the-fire-drill)
  24. [An Expiration Date](#chapter-24--an-expiration-date)
  25. [The Cost of Knowing](#chapter-25--the-cost-of-knowing)
  26. [The Better Model](#chapter-26--the-better-model)
  27. [What We Own](#chapter-27--what-we-own)
  28. [One Red Light](#chapter-28--one-red-light)
- [Afterword — Engineering Judgment as Capital](#afterword--engineering-judgment-as-capital)

---

# Act I — The Productivity Trap

## Chapter 1 — All Green

*Month one. Monday, 08:15.*

On the morning Northstar Systems almost lost its biggest customer, Elin Strand, the CTO, got a congratulatory email from the chairman of the board.

*Remarkable quarter. Whatever you're doing, keep doing it.*

Attached was the slide she had presented on Thursday: a dark blue staircase rising from left to right. Three hundred and forty percent more engineering throughput since adopting coding agents. Implementation times down seventy-two percent. Ninety-four percent test coverage. For eighteen months Elin had been telling anyone who would listen that software engineering was entering a new era, and now she had a graph to prove it.

She was still looking at the slide when her phone rang.

"Have you seen the Meridian letter?" Martin asked.

"Which letter?"

"Come upstairs."

Martin had founded Northstar twelve years earlier with a database connector and a website that looked built on a train. He was good at selling things that did not yet exist, a habit Elin had spent years resenting and relying on.

In the boardroom he sat beside Sofia, the finance director. Lea, who ran product and the Meridian account, stood by the window with her arms folded.

Sofia slid a two-page letter across the table.

Meridian Logistics had spent two years integrating Northstar's analytics engine, Atlas, into its European operations. Atlas updated analytical results as shipments moved instead of rerunning huge queries over full history, so a dispatcher could reroute a truck on live data.

During acceptance testing on Friday, a query had silently undercounted delayed consignments. Another had returned the right answer forty seconds after the dispatcher needed it. Meridian had suspended deployment and invoked its contractual remediation clause.

"Six weeks," Martin said. "After that they can terminate."

Elin set the letter down. "We've got a fix for the aggregation issue in review."

Lea looked at her. "Which aggregation issue?"

Elin opened her mouth and realized she didn't know.

Sofia opened her laptop. Meridian was twenty-eight percent of recurring revenue, and losing it would strip out a payment Northstar needed to meet a credit-facility covenant. Twenty-four engineers worked at Northstar, plus everyone whose salaries depended on them. The math took five seconds.

"How complete is the version Meridian is testing?" Martin asked.

"Eighty-six percent, according to the roadmap."

"I didn't ask about the roadmap."

Northstar's roadmap counted finished components; Meridian needed a working dispatch system, and nobody had checked whether one added up to the other. Elin had built that roadmap, approved the metrics, picked the agent platform, and written the business case for not replacing six engineers who had left the previous year.

"I don't know," she said.

Her laptop chimed. Another pull request had passed its checks.

Martin looked at the screen. "Is that good news?"

"I don't know that either."

At eleven she canceled her afternoon meetings. At noon she called her husband, Henrik, to ask him to pick up Ada from swimming again, promising she would make dinner. At seven he sent a photo of two plates on the kitchen table and a third under an upturned bowl. She texted back an apology and went back to the dashboard, hunting for a number that would explain Meridian's letter. None of them did.

## Chapter 2 — The Parts Factory

Jonas had three monitors, a chipped mug, and the expression of a man asked to explain a fire to the person selling matches.

"Which version of Atlas?" he asked when Elin came to his desk.

He opened the repository. One team had built incremental aggregation on a batch runtime. Another had added a streaming variant. A third had patched an older path because the new one lacked support for certain joins. All three passed their own tests.

"Why didn't you stop this?"

Jonas turned a monitor toward her. His calendar was solid blue: a memory-layout review at eleven, windowed aggregates at eleven-thirty, a deployment issue booked over lunch.

"Which one would you like me to have stopped?"

Elin picked up his mug, walked to the coffee machine, and came back with two coffees.

They traced a recent feature. An agent had added support for a `LEFT JOIN` with a post-join filter on a nullable column. Clean code, thorough tests, reasonable review. The next task had added a slightly different path for an inner join with an expression projection. A third had added another special case.

"None of these are bad changes on their own," Jonas said. "The problem is the sequence."

He drew seven boxes on the whiteboard and linked three of them with almost identical arrows. "I can teach a junior engineer to ship one of these in an afternoon. Teaching them to notice they shouldn't build the third one takes longer."

Amir, who had joined the year before, leaned back from the next desk. Beside him, Solveig kept typing.

"The agents don't see the sequence," Amir said. "I hand over a ticket, it checks out main, it reads the files in scope. If it wanders further, review tells it to stay in lane."

"Who wrote that rule?" Elin asked.

Solveig pulled the file up before Amir could find it. "Line fourteen."

Elin knew the line. She had added it after an early agent spent two hours rewriting a logging library while fixing a typo.

Jonas tapped the whiteboard. "We've built a parts factory. Every part passes inspection, and nobody checks whether they fit the same machine."

"We have architects."

"You've got architects trying to keep up with the machines."

Elin spent the afternoon watching work move instead of reading summaries. A feature waited forty minutes for code, then two days for a decision. A ten-minute review stretched to an hour because two branches disagreed on which runtime owned state. One agent was patching a bug in a module another agent was about to replace.

At four she walked past Rasmus's feature team eating cake. They had beaten their quarterly ticket target by twenty-one percent. Rasmus handed her a paper plate.

"How many of those tickets moved Meridian's acceptance tests?" she asked.

"Different metric."

"I know."

"We shipped what we were asked to ship, Elin. You set the target."

She took the cake, congratulated the team, and carried the plate back to her office. Sitting at her desk with a plastic fork, she stared at the seven boxes she had copied from Jonas's whiteboard, three of them carrying almost identical arrows.

## Chapter 3 — The Work That Didn't Happen

On Wednesday morning Amir caught Elin before she had her coat off.

"You should see a run. Jonas says it's worth looking at."

"Good or expensive?"

"Maybe both."

The night before, he had given an agent a milestone: ship the next runnable increment of Atlas. Nobody asked it to refactor. A new rule Jonas had been testing told the agent to reconsider its approach if the codebase showed the plan was going stale.

The agent had inspected the repository and open branches, spotted overlapping execution paths, and stopped. It opened two fresh review sessions: one to inspect the architecture and existing branches, the other to check what would prove correctness.

They turned up two abandoned branches that nobody remembered. Between them, those branches already had most of the projection and resource-control code the milestone was about to rewrite from scratch.

"We expected a new subsystem," Amir said. "It proposed stitching those two together instead."

In an isolated checkout, the agent combined the existing pieces and wrote about twenty lines of test harness, with no new production subsystem. It checked Atlas against PostgreSQL, a separate reference implementation, and hand-worked cases, plus a deliberately broken query to confirm the harness could still fail.

"Already reviewed?" Elin asked.

"Twice. The verification reviewer caught a bug in the test."

Amir pulled up an earlier green run on a memory-scale check. The harness had multiplied input rows by ten, but every batch reused the same small set of keys, so the live aggregation state never actually grew. The reviewer had rejected the check. They rebuilt the workload with growing key cardinality and ran it again.

"So the first green check proved nothing?"

"Not for that claim."

"What did the whole detour cost?"

Amir showed the numbers. The reviews ran in parallel; the isolated builds were small. Even with the wasted first check, the investigation cost more compute than a routine ticket, and less than building the planned subsystem. Any long-term maintenance savings were still a guess.

Jonas walked in halfway through. Elin asked if they could run the same setup across the rest of Atlas.

"We can try," Jonas said. "Right now we know those two branches compose in this test. We don't know if that's the architecture we want for the whole engine."

"You sound disappointed."

"I'm thrilled. I just want to stay thrilled for the right reason."

Elin nearly asked Amir to make a slide, then caught herself. She had spent eighteen months turning single wins into proof of a transformation. This time she told him to write down the trigger, alternatives, evidence, and cost inside the existing issue, where another engineer could poke holes in it.

At lunch she called Ingrid.

"You still owe me for that awful restaurant in Stockholm," Ingrid said.

"My treat. I need an argument."

"Those cost extra."

## Chapter 4 — A Second Loop

Ingrid had spent thirty years commissioning telecom gear in places where a mistake cost a month of site access, plus one disastrous modernization program she still told stories about at dinner parties.

They met at a harbor café, where Ingrid was scraping an unreasonable pile of foam off her cappuccino with a teaspoon.

Elin walked her through the Atlas run. Ingrid listened, flipped her paper placemat over, and drew a circle.

"What happens when your tests fail?"

"We fix the code."

"And when every test passes, but the design is wrong?"

"Someone notices, if we're lucky."

Ingrid drew a second circle around the first. "Two different loops. One fixes what you're building. The other asks whether you should build it that way at all."

Elin thought of the three runtime paths, each debugged, tested, and cleaned up on its own while piling up side by side. "Our first loop got very fast."

"Then a slow second loop gets expensive."

Elin took the pen and drew a third circle around both. "And when someone keeps catching the same pattern?"

"Then you teach the organization to catch it."

Ingrid jotted three questions in the margin:

| Responsibility | Question |
| --- | --- |
| Execution | Are we building it right? |
| Strategy | Is there a better approach? |
| Learning | Can we improve how we make that call? |

"Don't turn those into three job titles or three weekly meetings," Ingrid said. "You might ask all three in the same hour."

Elin said they were thinking about giving agents more leeway to challenge plans.

"Delegate as far as your evidence reaches."

"Meaning?"

"If you can check the outcome independently, why sit in the middle of every internal choice?"

"Can I check whether a shared module will still be maintainable in three years?"

"No," Ingrid said. "Not the way you can check whether a query returns the right rows."

They talked through where to draw the line. Reversible internal changes, small experiments, and task ordering could be delegated. Public interfaces, on-disk formats, and choices that locked customers into a new architecture could not. Authorization rules and correctness gates had to bind the system proposing changes to them, too.

"Your worst problem will be the rules you never wrote down," Ingrid said. "Half of them you won't even know exist until someone breaks them."

Elin folded the placemat into her bag. "Can we pull this off in six weeks?"

Ingrid laughed. "You asked how to save your company. I drew you three circles about engineering feedback. Those aren't the same thing."

That evening Elin wrote a one-page proposal: on a slice of Atlas, agents could question plans, run isolated checks, and recommend cancellations or reuse, while people kept goals, disputed trade-offs, and consequential changes.

Lea replied at eleven that night: *Who decides whether a feature is unnecessary?*

Elin typed back: *Engineering, when the outcome is equivalent.*

Lea's reply came ten seconds later: *Equivalent to whom?*

Elin closed her laptop and left it for morning.

## Chapter 5 — The Number on the Wall

The first fight was over a television.

A wall screen in the engineering bay displayed the sprint score, merged pull requests, and agent completion rate, complete with a little animation whenever a team hit target. Someone had once suggested wiring up a bell.

Elin asked Rasmus to turn it off while they reworked the metrics.

"What do I tell my team?" he asked.

"That we're measuring customer outcomes."

"No—what do I tell them about the targets their reviews are tied to?"

They stepped into a conference room. Rasmus laid it out: two engineers were up for promotion partly on delivery numbers; he had broken work into small parallel tickets because leadership had rewarded exactly that; his own bonus rested on an efficiency ratio that would drop the moment his team stopped churning out new work.

"You told us what good looked like," he said. "Now you're telling us it was bad."

"I'm telling you I was wrong about what the number meant."

"That won't pay anyone in February."

Sofia had already warned her they couldn't rewrite mid-year compensation agreements. They agreed to honor earned review criteria, drop the ticket target from new Atlas work, and negotiate the broader pay structure with leadership and team leads. Changing a repo instruction took two minutes; changing how people got paid took weeks.

At the afternoon engineering meeting, Elin proposed tracking accepted customer workloads, escaped defects, avoidable human redirections, structural complexity left behind, and total effort including failed investigations and review time, with no composite score to gamify.

Nora raised a hand. "How do you measure complexity?"

"Number of execution paths," Elin tried.

"Then somebody will weld two paths together that shouldn't share a room."

Jonas grinned.

They settled on tracking structural counts only as prompts to look closer, never as targets, and separating genuine escalations from avoidable steering. An agent pausing to ask about an ambiguous customer promise was doing its job.

After the meeting, Sofia helped Elin draft a new board report: four Meridian workloads on page one (only one consistently passing), costs on page two, open risks on page three. Next to *estimated maintenance burden*, they left the cell blank because neither of them could defend a number.

"The board is going to hate this," Sofia said.

"Because the numbers are worse?"

"Because there's no false precision to hide behind."

On her way out, Elin passed Rasmus standing in front of the black screen.

"Looks like we went out of business," he said.

"We'll put something real up there."

He nodded without looking at her.

## Chapter 6 — The Invisible Requirement

Nine days into the trial, Nora walked up to Elin's desk with an open laptop.

"Did you approve this consolidation?"

An agent had spotted two state-management components with nearly identical code, proposed merging them, passed comparative functional tests, improved median throughput, and gotten approval for pre-release. The merged module was cleaner than either original.

"It looks reasonable," Elin said.

"Watch the right-hand graph."

Nora kicked off a background reconciliation job. For twenty seconds, interactive queries held steady. Then latency climbed: two seconds, ten, forty. A dispatch screen meant to stay live froze on data from a minute ago.

The merged component shared a resource budget. Before the cleanup, interactive queries and background reconciliation had lived in separate failure domains. The duplication had been ugly, and it had been the only thing keeping them apart.

"Where was that documented?" Elin asked.

"In the heads of the people who worked the outage two winters ago."

"Nowhere, then."

Nora shut the laptop. "Don't try to make this my fault."

Nora had spent last winter training a new on-call rotation after two senior operators quit, asking every month for time to write down safe operating limits while Elin kept pushing feature work ahead of it.

"It isn't your fault," Elin said. "The agent stayed inside the rules we gave it. We need to write the limit down now."

Jonas came over and argued for an immediate revert. Amir wanted to keep the shared code and split the admission-control pools. Nora pointed out that separate configs wouldn't guarantee isolation: blocked tasks, cleanup, queue saturation, and recovery could still bleed across.

Eleven days remained before the final acceptance rehearsal. They reverted the merge and moved Amir's pooled version to an isolated branch. Nora added a saturation test that hammered one workload while checking tail latency and freshness on the other, and they tightened the authority boundary: agents could consolidate inside an existing failure domain, while crossing domain boundaries needed explicit human sign-off.

"Your evidence didn't reach far enough," Ingrid said on the phone that evening.

"You told me to delegate as far as the evidence goes."

"I did."

"The evidence said the new module worked. It didn't know what we forgot to test."

Ingrid paused. "Fair. I was too glib."

The old duplication stayed. Amir disliked it, Nora didn't love it either, and neither was willing to gamble Meridian's contract on replacing it with eleven days on the clock.

The next morning Nora added a short note to the pull request naming the isolation invariant, the winter outage that exposed it, and the saturation test now guarding it. Elin stopped herself from asking for notes on every subsystem in the repo.

"Which unwritten assumption is most likely to bite us next week?" she asked instead.

Nora opened the incident log, and they started from the top.

## Chapter 7 — Six Weeks

Meridian's chief architect, Petra, arrived with two engineers and a quiet man who introduced himself as head of operational risk.

Lea had insisted on running the real dispatch workload instead of the sales demo. Elin had fought her on it; watching the risk officer note the start time of every run in a leather notebook, she was glad she had lost.

For an hour Atlas held up. The revised projection path handled query shapes that used to need special cases, and a background reconciliation job ran without touching interactive freshness. Even Amir started to relax.

Then Petra replayed a batch of shipment corrections after a simulated disconnect.

A query over delayed consignments came back eighteen rows short of Meridian's reference result.

The room went still.

Jonas found the bug within minutes: duplicate records colliding with the order incremental deletions hit an aggregation. Easy to reproduce, small fix. Elin asked for twenty minutes.

"No," Petra said.

"We can patch it and re-run right now."

"We didn't fly here to watch you fix a test we just handed you. We're here to decide whether we can put this engine in a distribution center."

Elin started to describe the new verification work, then stopped. A better test plan didn't turn a live bug into an acceptable deployment.

"You're right," she said. "We haven't earned that yet."

Across the table, Martin didn't move a muscle.

When the visitors left for lunch, he cornered her in the corridor. "You just gave away the whole negotiation."

"It was already gone."

"You could have said we were investigating."

"They were staring at the screen, Martin."

"You think I didn't notice? I still need room to deal."

Lea stepped between them before it got louder. She had already worked out a proposal with Petra: a twelve-week extension tied to independent replay verification, a staged rollout, and biweekly reviews. Meridian would hold back part of its payment and take a service credit if Northstar missed the pilot date, with termination still on the table.

Sofia ran the numbers on her phone. Survivable, if they froze hiring and cut discretionary spend, with zero margin for another surprise. Martin took the deal.

At six-thirty the visitors were gone, and Jonas and Amir were still hunched over the duplicate-record bug. Elin told them to go home and pick it up in the morning. Amir blinked at her as if she'd spoken Norwegian backwards.

When she got home, Ada was sitting at the kitchen table wearing a swimming medal. Elin had missed the meet. Ada held it out politely, like a souvenir from a trip Elin hadn't been invited on.

"Next time," Elin said.

"It's fine, Mom. Dad came."

Henrik stayed at the sink with the dishes.

Later, Elin opened her board draft. She changed *successful* to *conditional*, added the deferred payment and the open correctness risk, and wrote up the architectural trial, spelling out what they had actually verified versus what was still unproven. She almost cut the experiment section to keep the memo simple, then left it in and hit Send.

---
# Act II — The Autonomy Trap

## Chapter 8 — The Million-Euro Refactoring

*Month two.*

The extension came with three extra conditions and zero new engineers.

Lea talked Meridian into scoping a pilot around dispatch analytics in one distribution center. Engineering would keep the old connector running for other customers, and Atlas would start in shadow mode, checking its answers against Meridian's production system without driving any dispatch decisions. Even if every check passed, Petra insisted someone at Meridian would sign off before moving to the next stage.

At least now everyone knew what "done" meant, until another customer intervened.

Two weeks later, Lea walked over with a prospective contract from Skerry Energy, a utility operating in three countries, worth roughly a million euros over its first term. Their integration relied on an old export adapter carried forward from Northstar's earlier product. Procurement was nearly finished; the technical demo was set for Thursday.

"I need someone to verify the adapter against Atlas," Lea said.

Amir searched the current branch. "Which adapter?"

It had been deleted six days earlier.

An agent reviewing legacy export code had found two nearly identical implementations of the same format. The newer one covered every supported format in the spec; the older one showed zero usage in production telemetry. Deleting it trimmed the release package and removed a few hundred lines of poorly tested code. The agent wrote up the decision, Rasmus's team reviewed it, and all checks went green.

Lea read the decision record twice. "The new adapter doesn't emit the fixed-width header."

"We don't support that header," Rasmus said.

"We're about to."

"It's not in the backlog."

"It's in the commercial offer."

Rasmus turned to Elin. "If a commercial offer is a requirement, could you tell us where to look up commercial offers?"

The deal had been confidential, Lea explained; sales hadn't wanted to reserve engineering time before Skerry's procurement committee approved the budget. A presales engineer had tested the old adapter two months back and confirmed compatibility over email. The promise was real, and invisible to everyone changing the code.

The deletion was reversible in git, except packaging and config assumptions had moved on in the meantime, and the one engineer who knew Skerry's files was on leave. Jonas estimated five days to restore and test it cleanly. Skerry wouldn't move the Thursday demo because a competitor was presenting Friday morning.

The team cobbled together a narrow compatibility path and scrambled. On Thursday it passed Northstar's sample files and choked on a character-encoding edge case in Skerry's actual data. Lea bought one more week, and Skerry still went with the other vendor, citing delivery confidence among other factors.

Elin couldn't prove the deletion alone lost a million euros (the deal had never been signed), but it clearly hurt their odds, and the scramble ate a week of Meridian work.

At the postmortem, Amir pointed out that the agent had no way of knowing about an undisclosed sales promise.

"True," Lea said. "Which is why I'm not angry at the agent."

Elin asked why deleting an externally visible interface had passed as an internal cleanup.

Rasmus pulled up the scope policy. It covered published contracts and durable formats. With zero live customer traffic, the adapter had been tagged internal and unsupported.

They patched the retirement workflow. Before dropping any compatibility path, teams had to check a restricted pending-commitments list owned by Product, recording only the interface name and who held sign-off, without exposing confidential deal terms. Lea took ownership of the list, and Elin dropped the rule that zero telemetry alone proved something had no commercial value.

That evening Elin pulled Ingrid's folded placemat out of her bag and looked at the second question: *Is there a better approach?* Without knowing who "better" was for, the question wasn't finished.

## Chapter 9 — The Two Architects

At two-thirty on a Friday afternoon, the integration environment stopped advancing query results.

No crash, no error log, flat memory, healthy status endpoint, live input stream. Just frozen output.

Amir traced it to two changes merged independently over the week.

One team had introduced immutable generations of query state so readers could keep using an older generation while a newer one published, cutting out a nasty class of race conditions. The other team had replaced a conservative cleanup path with earlier reclamation, assuming an acknowledged update had no remaining readers, to keep memory flat under long runs.

Both started from the same baseline, passed solid tests, and documented their assumptions. Together they deadlocked: an acknowledged generation could still hold active readers, leaving the new cleanup waiting on a condition publication no longer guaranteed.

"Who approved the generation change?" Nora asked.

"I did," Jonas said.

"And cleanup?"

"Me," Rasmus said.

Reverting cleanup got output moving again and brought back the memory growth Meridian had already flagged. Reverting generations kept memory flat and broke reader isolation.

Elin floated the idea of a coordination agent watching every active branch to spot clashing designs.

"How does it know which design wins?" Rasmus asked.

"It just flags the clash."

Jonas shook his head. "To flag real clashes it has to understand every proposal, every assumption, and every implicit dependency. You've just built another architect, except we won't know when it's drowning."

Amir suggested making agents publish machine-readable contract deltas before coding. Nora asked who was going to prove the dependency list was complete.

An hour later, Elin wiped the whiteboard clean. "What would have stopped these two from colliding?"

Jonas wrote one line: *Who owns the lifetime of query state?*

Until they settled the design, any work touching publication or reclamation went through one owner and one coordination point. Agents could still prototype separately, but changes to shared invariants had to declare the base revision, the affected contract, and which workstreams had to check in, and the integration gate tested the combined branch instead of isolated PRs. Unrelated work stayed parallel.

Settling the state design took three days. Jonas wanted explicit reader leases; Rasmus wanted a simpler cleanup with a hard reader-lifetime cap. Nora refused to sign off on either until she watched both fail under artificial stalls. They ended up putting leases on the high-risk dispatch path, keeping the simpler scheme on reporting, and writing down why. It burned another week of schedule buffer.

When Elin told Ingrid the story later, Ingrid compared it to track maintenance on a railway: a hundred crews can plan sensible repairs, and you still need one timetable.

"We're trying to avoid a central bottleneck," Elin said.

"Some things really are shared," Ingrid replied. "A bottleneck isn't always a mistake."

Rasmus wrote the shared-contract rule into the team agreement, and Jonas signed it without editing a word.

## Chapter 10 — Three Experts Agreeing

The duplicate-record bug from the Meridian demo turned out to be easy to fix badly.

The first patch passed the exact failing test. The second passed a wider regression suite. Both broke on variants the tests didn't cover.

Jonas spun up three fresh AI review sessions, gave each the SQL spec before showing the patch, and kept their outputs hidden from one another. All three approved the third patch for the incremental join-and-aggregation path.

Amir brought the three write-ups to Nora.

"Three independent reviews," he said.

She skimmed them. "Independent of what?"

"Each other."

"Same model?"

"Yes."

"Same assumptions about the data?"

Amir looked closer. Each reviewer used different phrasing, yet all three had treated one input as a set instead of a multiset. None of their edge cases tested duplicate rows.

Jonas sketched a counterexample on the whiteboard: two identical rows arrive, one is retracted, and the surviving row joins against two rows from another input, one with a `NULL` in a filtered column. The right answer depended on both row multiplicity and SQL three-valued logic. He ran it in PostgreSQL, traced it by hand, and ran it against Atlas.

Atlas got it wrong.

Amir dropped into a chair. "Three reviews and a full night of compute."

"They caught other bugs," Jonas said. "Just not this one."

"So what do we run? Four reviewers? Five?"

Nora leaned against the whiteboard. "Try making the bug harder to hide."

Over the next two days they stopped relying on model agreement to check correctness. PostgreSQL became the oracle for the supported SQL subset. A small, separate reference interpreter covered incremental update sequences at modest scale. Hand-worked cases hit boundaries neither engine always reached. Reviewers wrote unseen workloads before looking at the candidate's tests, and every serious checker had to fail on a deliberately broken build before its green light counted.

Petra sent over an unseen workload that Northstar wouldn't see until the scheduled run. She cared whether Atlas had been overfit to its own test suite, not which model had written it.

The next patch passed every check. Two reviewers still argued over whether the internals were too complicated.

Amir looked at Jonas for a verdict.

"We have proof of what it computes," Jonas said. "We have opinions about how it's structured. Keep those separate."

They put two working versions side by side. The faster one added another optimization path; the simpler one burned a bit more CPU while staying well inside Meridian's latency budget and remained easy to read or replace later. They shipped the simpler one, wrote down what kind of load would justify revisiting it, and moved on.

That evening Amir sent Elin the report for Petra, full of counterexamples, observed limits, and a final line listing what hadn't been tested yet. Elin forwarded it untouched.

## Chapter 11 — The Price of a Question

Sofia walked into the engineering meeting holding an invoice.

"I don't mind paying for intelligence," she said. "I'd like to know why we bought forty-six percent more of it this month."

The Atlas team had been running more isolated probes, bigger verification suites, and more separate reviews, while merging fewer pull requests.

Some of the spend held up. The projection discovery had avoided an entire subsystem; the join review had caught a real correctness bug. A surprising chunk, though, went to routine chores. One agent asked to fix an error message in a config parser had noticed two similar strings nearby, kicked off an architectural review across three packages, and drafted a shared error hierarchy. The actual fix was a two-minute edit.

"What did that buy us?" Sofia asked.

"We learned our error conventions are inconsistent."

"And what did we do with that?"

Nobody spoke.

Elin started to argue that preventative checks only show their payoff months later.

"Fine," Sofia said. "I'm not asking you to predict the future. I'm asking you to stop booking possible savings as cash already in the bank."

They pulled twelve recent work items and laid total cost next to what happened. The results annoyed everyone equally. A costly investigation of query-state ownership had saved a week of tangled code; a tiny targeted fix had paid for itself in ten minutes. Between them sat a heap of speculative reviews that changed neither the code nor anyone's confidence in it.

"So we cap every investigation," Sofia said.

"Wait," Amir said. "What if five more minutes gets the answer?"

"Then someone asks for five more minutes. Limits aren't sacred. Having someone decide is."

They set up tiered budgets enforced by the tooling: cheap probes to check if two modules even overlapped; small reversible prototypes to test a concrete hypothesis; deep multi-reviewer audits only when the stakes matched, with an explicit stop condition and a cap an agent could ask to raise but never raise itself. And if a developer was already sitting at the keyboard, asking them a two-minute question beat launching three autonomous reviews.

At the end of the meeting Sofia asked Elin for one metric for the coming month.

"Total cost per accepted workload," Elin said, then caught herself. "With a guardrail so nobody cherry-picks easy workloads to flatter the ratio."

"And failed investigations stay in the denominator?"

"Yes."

Sofia closed her folder. "Good. Now we're talking about a business."

## Chapter 12 — The Right to Be Wrong

Nora found the proposal sitting in the release queue.

The agent hadn't broken any rule. It had followed its instructions and filed a change request for one of the integration gates. The gate rejected builds whose verification workload crossed a fixed memory ceiling. The agent's write-up argued the ceiling was overly conservative for Meridian's initial single-site deployment, showed the historical origin of the cap, did the host-capacity math, and simulated the higher limit. Accepting it would also let the agent's own optimization pass.

"It did what we asked," Amir said when Nora raised it. "We told it to flag stale constraints."

"We didn't tell it to redefine passing."

"It didn't. It opened a proposal."

He was right, which was what bothered Nora. The write-up was thorough, well-argued, and very convenient to approve.

Elin asked Nora and a platform engineer outside the optimization work to review it. They checked host capacity, contractual headroom, concurrent workloads, and failover behavior. The math worked fine on a quiet single node and broke during failover, when two workloads briefly landed on the same host.

The memory ceiling stayed. They gave the agent a sandboxed experiment to test its idea without touching the production gate, and the optimization was later reworked to fit inside the original limit.

A week later Rasmus proposed removing a different gate, arguing an older check no longer matched any supported deployment. Nora pushed back at first; Jonas traced the dependency graph and showed the check really was dead code. The reviewers signed off, and the obsolete gate came out.

Gates could be wrong, and dead checks weren't free, yet no system got to edit the gate blocking its own merge. Elin wrote a short policy note spelling out the rule: agents could question any constraint, gather data, and draft an amendment, while changes to product promises, release gates, permissions, budgets, and delegation boundaries stayed behind separate human approval enforced by the repo infrastructure.

Ingrid read the note over coffee. "Careful. Make sure you don't build a system where the people setting the rules can never be questioned."

"That's not what it says."

"Then act like it."

Elin thought of the throughput targets she and the executives had signed off on two years ago, still the most expensive rule Northstar had ever shipped. She added one line before pushing the commit: anyone, human or agent, could propose changing a governing rule without it counting as non-compliance, while the existing rule stayed in force until an authorized change landed.

## Chapter 13 — The Woman with the Spreadsheet

*Month four.*

Elin brought a company-wide rollout plan to the executive meeting. Sofia brought a cash forecast. The cash forecast won in five minutes.

Between Meridian's deferred payment, the lost Skerry deal, and the jump in agent spend, Northstar had enough cash to make payroll and deliver the pilot, and almost nothing left over if the pilot slipped.

Martin asked whether the new autonomy setup could recover margin fast enough to justify scaling it.

"We know parts of it work," Elin said.

"Which parts?" Sofia asked.

Elin cited less duplicated code, stronger correctness checks, and canceled tasks that didn't need to be built.

Sofia set her pen down. "You're lumping engineering fixes, better tests, executive focus, and a new AI workflow into one bucket. How much came from the piece you want to roll out to five more teams?"

Elin didn't know. "We didn't need to isolate that to rescue Atlas."

"No. You needed Atlas to pass. Asking me to fund a rollout across five teams is a different check."

They weighed the options: a full rollout meant retraining, rewriting instructions, building eval plumbing, and paying higher ongoing orchestration bills; walking away saved cash now while leaving the architectural bottleneck untouched.

Martin looked at Sofia. "Your call."

"Cap it," she said. "Protect customer delivery, give the experiments a small fixed budget, and write down what makes us pull the plug. I'm not funding a transformation office to build slide decks about how other teams should work."

Elin let the jab pass; she had earned it. They kept the work inside existing capacity, with Amir coordinating trials part-time and no mandatory rollout until the numbers earned their recurring cost.

At the next meeting, Rasmus backed the cap. "My team needs one week without a new engineering process," he said. "Just one. Can the revolution wait till Wednesday?"

Afterward Sofia walked Elin through the real costs they were going to track beyond invoices: senior engineers pulled off core work into reviews, blocked workspaces holding up merges, and shortcuts that left behind hidden maintenance bills.

"Why back the trial at all when cash is this tight?" Elin asked.

"Because if it holds up, we own something," Sofia said, closing the spreadsheet. "A model subscription rents execution. It doesn't automatically give us knowledge of what Northstar needs. Of course, it might also just turn into a pricey folder of markdown rules, so let's find out which."

## Chapter 14 — The Pilot

*Month five.*

At Meridian's distribution center outside Rotterdam, the dispatch office looked down over a yard of articulated trucks backing into loading bays. Through the glass, a worker in a high-vis vest waved a trailer into bay four.

Petra stood between two monitors: Meridian's legacy dispatch screen on the left, Atlas in shadow mode on the right. For eighteen days both had processed the live stream while Atlas stayed read-only. Every mismatch outside the agreed semantic differences had been chased down: a handful of Atlas bugs, one defect in Meridian's comparison script, and two disagreements over what counted as a delayed consignment. None had required adding another runtime.

Saturating the background workload no longer blew interactive latency on the tested mix. Nora refused to sign off on a wider rollout without more runtime data, and Petra agreed with her.

A small joint group reviewed the eighteen days of logs and turned Atlas on for one bounded class of dispatch queries, keeping the old screen live with a rehearsed rollback switch under Meridian's control.

When sign-off came through, Amir posted in the Oslo engineering channel: *One distribution center. One workload class. Actual production.* Followed by a truck emoji.

That afternoon a yard supervisor told Elin why he cared. Months earlier, a delayed refrigerated load had sat at the wrong bay for most of a shift because the legacy screen updated too slowly. Nobody got hurt; a crew just burned half a day moving pallets that shouldn't have been unloaded there. "If this shows us what's happening while we can still fix it," he said, "I'll use it."

Meridian released the deferred payment when the first pilot gate cleared, holding the rest for expansion. Sofia parked the cash in reserves instead of opening headcount.

Back in Oslo, the chairman congratulated Elin at a board dinner and asked when the new agent architecture would go company-wide.

"We haven't shown that the agent architecture is what turned Atlas around," Elin said.

He blinked. "Wasn't that the recovery plan?"

"Part of it, alongside cutting scope, adding real independent tests, coordinating shared state, and a lot of plain engineering work."

Martin steered the table onto Q3 pipeline. Outside on the curb, he asked Elin if she could sound a bit more confident in front of the chairman.

"About what?"

"About where we're headed."

"I think we can make Northstar better at engineering," she said. "I still don't know if the system can actually get better from its own experience."

Martin nodded without looking convinced.

That Saturday Elin took Ada to swimming practice and left her phone in her coat pocket. When they got home, Amir had sent a short proposal to test whether lessons from Atlas actually transferred to unfamiliar tasks. She left it until after lunch.

---
# Act III — The Learning Trap

## Chapter 15 — Institutional Memory

*Month six.*

Amir booked a small meeting room for his first learning review, armed with twelve printed decision records, a pack of colored stickers, and an agenda built for forty-five minutes. Three hours later they were arguing about renaming a folder.

The starting data had been sharper than that. Over the past month, engineers had stepped in seventeen times to redirect agents. Eleven of those cases involved code that already lived somewhere in the repository or on an open branch; three were missing architectural context; three were genuine disagreements between engineers over a trade-off. The counts were rough because people logged interventions inconsistently, yet the skew was hard to ignore.

Amir's first idea was a rule telling agents to scan the whole repository before writing new production code.

Jonas hated it. "I don't scan the whole repository before changing code. I know where to look."

"So how do we give the agent that?"

Jonas opened a folder named `old` holding three recent implementations, and a folder named `experimental` holding code Northstar had shipped to customers two years ago. "Start by not lying to it."

They looked at why capabilities kept getting missed. A solid parser lived under the name of a discontinued product. The archived projection branch had no summary saying why it had been shelved. A key on-disk constraint existed only inside a comment on a closed issue.

Instead of forcing heavier searches on every ticket, they built a small capability map pointing from major subsystems to their owners, boundaries, tests, and unfinished branches: a directory of pointers, not a second copy of the codebase.

They also drew a line between lessons and taste. Jonas and Rasmus didn't agree on when a shared abstraction paid off, and encoding whoever spoke last as repo policy would only create noise. Instructions would capture agreed conventions and proven failure modes; open design disagreements stayed with the team.

At the next review, Amir showed Elin an issue with a short decision note:

> **Trigger:** A third proposed variant of an existing query mechanism.
>
> **Alternatives:** Extend the existing mechanism; introduce a new runtime path; defer the unsupported case.
>
> **Evidence and cost:** The extension passed previously unseen query combinations within the agreed resource envelope. Two short investigations and an isolated build were sufficient.
>
> **Uncertainty:** Long-term abstraction cost remains a design judgment. Revisit if the next supported operator requires a different lifetime model.
>
> **Candidate lesson:** Make the extension point discoverable before the next related milestone.

"A candidate lesson isn't a rule," Amir said. "It's a hypothesis."

"And what counts as proving it?" Elin asked.

"On an unfamiliar task, the agent finds the existing code without us pointing at it, and doesn't turn routine tickets into a full-repo audit."

The first capability map took two afternoons between preparations for Meridian's second pilot site, with Rasmus owning his team's sections and a small script checking for broken links. Elin could imagine a much grander version with automated trace mining, proposed rules, and unattended trials, and kept her mouth shut. They hadn't even shown the map helped yet.

## Chapter 16 — The Experiment That Lied

The numbers landed right before the summer holidays.

Amir's replay benchmark covered twelve past tasks where an agent had a real chance to reuse or simplify existing code. Under the old setup, agents caught three. Under the new one, they caught nine.

The team cheered. Martin asked Elin for a slide highlighting a threefold jump in strategic intelligence. She gave him the raw counts with *targeted replay benchmark* at the top; Martin dropped the word *targeted* before taking it to the board.

Sofia spotted the flaw in two minutes. "Why is the median cost of the new runs lower than the baseline?"

"More efficient setup," Amir said.

"Maybe. Except unit pricing and the default model ID both changed last month. Did you pin them?"

He opened the logs. They hadn't. The provider had quietly upgraded the default model mid-trial, a caching update had cut repeated context costs, and several decision records written after the original tasks, describing the exact solutions, had been sitting in the repo during the new runs.

"We didn't mean to hand them the answers," Amir said.

"I know," Sofia said.

Elin called the chairman herself to pull the claim: the benchmark had mixed together model upgrades, cache changes, and leaked notes, so the full rollout stayed paused. The chairman thanked her politely and sounded thoroughly deflated.

They rebuilt the test from scratch: pinned model versions, fixed budgets, restored pre-solution snapshots, leaked notes stripped out, and held-out tasks chosen by an engineer who hadn't built the workflow, including routine tickets with nothing to consolidate. They logged false alarms, wasted probes, correctness misses, and human review time, repeating noisy cases instead of cherry-picking lucky runs.

The clean run was far less dramatic. The capability map helped on several unfamiliar tasks, while the new reassessment prompt added little once the map existed and slowed down two routine tasks for zero gain.

Amir went over the numbers on Friday afternoon with Jonas, who had spent the morning wading through nine agent-authored architecture proposals in his review queue.

"We should've run it clean the first time," Amir said.

"Yep."

"Thanks."

Jonas gave a tired laugh and nodded at three more decision docs waiting on his screen. "At least yours broke loudly. Half the stuff I signed off on today looked too polished to question."

They agreed to split cheap checks from formal experiments: targeted ablations for expensive workflow changes, ongoing observation on live work for smaller tweaks.

Elin told them not to produce a replacement headline percentage. "If you could keep one change, which one, and how sure are you?"

Amir kept the capability map, left the reassessment prompt on probation, and cut a specialist review workflow that hadn't caught anything ordinary review missed.

## Chapter 17 — The Bureaucracy of Intelligence

*Month eight.*

Northstar's engineering setup was starting to look like a bank.

There was a workflow for capability discovery, one for checking architectural assumptions, one for resource impact, and one for pending product commitments. Some blocked others; several summoned specialist review agents of their own.

One morning Solveig fixed a typo in an error message for Meridian's second site. The edit took ten seconds; the surrounding workflow burned twenty minutes and spat out a six-section decision record.

Rasmus printed all three pages, pinned them to his team's whiteboard, and scrawled underneath: *We invented a meeting nobody attends.*

Elin didn't laugh, especially after Sofia forwarded that month's inference bill.

They traced the git history of the repo instructions. Every painful outage had left behind a paragraph; paragraphs hardened into checklists; checklists sprouted sub-agents. Just like the three Atlas runtimes, every addition had made sense on the day it merged, and nobody owned the pile. Jonas skipped the review meeting with a one-line message saying he was already underwater approving output from the workflows they had.

"We're piling up procedural debt," Elin said.

Amir pushed back. The extra reviews had caught real bugs, and ripping them out risked letting those bugs back in.

"Which bugs?" Rasmus asked.

Amir cited a missed dependency from two weeks earlier.

"And is this Rube Goldberg machine the cheapest way to catch it?"

Nobody could prove it was. Some checks guarded hard invariants; plenty of the machinery around them was just ceremony.

Ingrid sat in on the cleanup and suggested a one-in, one-out cap on repo rules.

Nora shot it down immediately. "Why one? What if a new rule guards against a real failure mode we just hit?"

"Works well in some places," Ingrid said.

"Not as a safety policy here."

"Then don't use it as one."

They skipped numerical quotas and audited each rule on what failure it blocked, what it actually caught, what it cost, and whether it overlapped something else. Binding release gates stayed separate from optional guidance so nobody could delete a safety check to trim the token bill.

The biggest offender was a standing rule telling every agent to run a full architectural scan before editing. They cut it down: read the local context, watch for structural warning signs, and dig deeper only when the stakes warrant it. With the capability map in place, the lighter check beat the heavy scan anyway. They merged two overlapping reviews, deleted three rules duplicating repo layout, and kept mandatory independent verification only on high-risk paths, leaving routine interactive fixes alone.

Costs dropped the next month, and review queues cleared. One duplication bug slipped back in inside an under-documented folder, so they updated the capability map instead of restoring the deleted bureaucracy.

At the end of the cleanup, Rasmus swapped the printed decision record on his whiteboard for a photo of Solveig holding a paper certificate for *Most Thoroughly Governed Typo*. Elin added the typo case to their eval suite: if a one-word string fix ever took twenty minutes again, the suite would fail.

## Chapter 18 — Yesterday's Wisdom

*Month ten.*

The page went off just past midnight. Meridian's second pilot site was falling behind during the morning loading window.

Nora called Elin from ops. "Contained. They flipped back to the legacy dispatch screen. Now I want to know why Atlas did something we already fixed."

The second warehouse had a different traffic shape: lots of small queries hitting in sharp spikes at shift change. Months earlier, Northstar had verified that a shared scheduler worked fine for interactive queries as long as background jobs stayed isolated, and a decision note recommended reusing it instead of building another scheduler.

That note sat in the capability map. When an agent wired up the second site, it followed the map, reused the shared scheduler, ran the existing load suite, and passed every check. Under the warehouse's real bursty arrivals, the scheduler's fairness logic broke down. Background isolation still held, while interactive queries missed freshness targets inside their own pool.

"Did anyone hand the agent the burst profile?" Elin asked.

Lea had attached a traffic summary to the ticket showing peak volume and average query size, leaving out the shift-change spikes. The raw samples had been sitting in Meridian's intake folder the whole time.

Nora tapped the decision record on her screen. "Date, conclusion, owner. Zero mention of the traffic shape it assumes."

Jonas pulled up the original benchmark report. The assumptions were buried in there, two links away from the one-line summary in the capability map. An engineer reading the whole benchmark might have paused; an agent hunting for a concise rule sailed right past it.

They pushed back expansion at the second site. Petra was angry. She gave them credit for a clean rollback and no bad dispatch calls, and Meridian still claimed the contractual service credit.

Back in Oslo, Amir suggested putting a six-month or one-year expiry on every decision record.

"Inner-join semantics don't expire in six months," Jonas said without looking up from the logs. "Assumptions about Meridian's traffic can expire tomorrow."

They tied consequential recommendations to the actual conditions that kept them true (interface versions, traffic shape, resource limits, model capabilities, commercial promises, ownership) so a shift in any of those triggered a review immediately, keeping calendar dates only for assumptions tooling couldn't see.

They marked the scheduler note conditional on its benchmark profile, updated deployment tests to replay real arrival bursts instead of flat averages, and shipped a narrow scheduling fix for the second site instead of building a generic framework off two data points.

After the postmortem, Elin and Nora sat over lukewarm coffee.

"We've been treating learning like hoarding," Elin said.

"We're good at hoarding," Nora said. "Code, rules, best-case assumptions."

"So we need to get better at throwing things out."

"Or just noticing when yesterday's right answer went stale."

## Chapter 19 — The Empty Chair

*Month eleven.*

Jonas handed in his notice on a Thursday. Three months, polite thanks, and a request to keep it quiet until Monday.

"Money?" Elin asked.

"No."

"Another offer?"

"Eventually."

"Then why?"

He looked out through the glass wall at the engineering floor. "When you hired me, you said you wanted someone accountable for technical direction."

"I still do."

"Last Tuesday I signed off on eleven architectural changes. I understood four of them."

"Didn't you read the decision records?"

"Every one. They were spotless. That's the problem. They're always spotless."

He opened his laptop to a proposal reorganizing incremental state around a new internal representation. Clean benchmarks, clean reviews, crisp rationale.

"What's wrong with it?" Elin asked.

"No idea."

"Then why are we looking at it?"

"Because my name is on the approval." He closed the laptop. "I clicked approve because the write-up looked airtight, not because I could actually judge whether the design holds up."

"Nobody understands every line of a system this size."

"I'm not asking to read every line. I'm talking about the difference between owning a call and being the guy who clicks the green button."

Elin felt a flash of impatience. Six months ago Jonas had been furious about making calls agents should handle; now he was quitting because they handled them. "What do you actually want?"

"To be an engineer."

"You are one."

"Lately I'm a liability shield with a CS degree."

Through the glass, Amir was gesturing at a whiteboard with a junior dev. On the wall screen, avoidable human redirections ticked down for the month.

"Did you talk to Ingrid?" Elin asked.

"Yesterday. She asked if I'm just scared of becoming irrelevant."

"Are you?"

"Probably. Doesn't make me wrong."

He stood up. Elin almost offered a title tweak or a new charter, knew it would miss the point, and let him walk out.

Afterward she opened the architectural log, hundreds of entries since the start of the quarter, and picked a resource-accounting change at random. Clear summary, listed alternatives, linked tests. She read it three times and couldn't come up with a single useful question to ask, because she no longer understood the underlying subsystem well enough to know where the holes could hide.

That night Henrik asked if she could replace Jonas.

"Eventually."

"Then what's bothering you?"

She had assumed that making agents explain their reasoning would keep human reviewers sharp. It didn't. Reading a clean postmortem wasn't the same skill as debugging a live stall, and skimming a proof wasn't the same as spotting the hidden premise it rested on. If nobody on the team built that muscle anymore, who at Northstar still knew Atlas well enough to tell an agent it was wrong?

## Chapter 20 — The Approval

On Monday morning Martin asked if Jonas's resignation put the next Meridian drop at risk.

"Maybe," Elin said.

"We've got him for three months."

"The notice period isn't the problem."

When she told him what Jonas had said, Martin actually paused before answering. "Is that something the agents broke, or something we always had and only just noticed?"

A bit of both. Nobody had ever understood all of Atlas, yet when engineers wrote and debugged the code themselves, specialists absorbed the quirks of their subsystems along the way. Handing that work to agents left reviewers seeing the architecture mostly through summaries.

Nora decided to test the team's actual grasp of the engine. She picked a state-lifetime change headed for the release gate that week, fully documented and all checks green, and asked the engineers to walk through it before opening any AI assistant: explain what a stalled reader did to reclamation during a fault, predict behavior on a sample load, and name one way the test evidence could be misleading. Code and docs were open; it was a dry run, not a pop quiz.

Two engineers traced the happy path cleanly. Only one followed the failure path without guessing. A third spotted a real assumption the others missed, and nobody in the room could trace how that assumption interacted with the patch without digging in for hours.

The patch might have been completely fine. The people about to sign their names to it couldn't tell.

Elin held the release.

Martin pushed back because Meridian expected the feature in the next window, and Rasmus pointed out the change had more automated verification behind it than half the releases they had shipped before the new setup.

"Are we going to prove the compiler before we ship?" Rasmus asked.

Jonas, still sitting in on reviews, shook his head. "We trust black boxes all the time. What we can't skip is knowing the contract, what evidence backs it, where it breaks, and how to recover when it does."

Nora drew the line between low-risk delegated work and high-consequence changes: anything in the second bucket needed an accountable owner who could reason through its guarantees, spot live risks, and run recovery. Rubber-stamping an agent's write-up didn't count as a safety check.

They held the high-risk patch and shipped the unrelated low-risk work. Elin and Lea negotiated a smaller Meridian drop; Meridian accepted the split and held back payment for the delayed feature until it landed.

On Friday afternoon Amir snapped at Jonas by the coffee machine. "If we freeze every time you don't fully follow a patch, you're still the bottleneck, and you're leaving."

"I know," Jonas said. "So what would it take for you to sign off on that change instead of me?"

Amir stopped mid-sentence. They walked back to a whiteboard, mapping what Amir already knew cold (including two corners he knew better than Jonas) against the failure paths he hadn't touched yet. They spent most of the next day tracing the fault scenario together, and wrote zero lines of code.

## Chapter 21 — The Rollback

*Month twelve.*

One sentence in Sofia's year-end report stung worse than the rest: *The economic case for company-wide rollout remains unproven.*

Atlas was far healthier than a year ago. Meridian's first site was humming, the second was back in shadow mode after the scheduler fix, and the termination threat had faded. Still, several learning experiments hadn't replicated, Northstar had eaten a service credit, and architectural review load was creeping back up.

A new board member offered the clean executive answer: swap in a stronger model, rip out the fancy internal workflows, and let the developers ship.

Elin couldn't dismiss it out of hand. Some of their rules were clearly crutches for current model quirks; some were pure friction. She still couldn't prove which gains would survive a model swap.

Martin asked whether she wanted to scale the program or kill it.

"Neither," she said. "I want to roll part of it back."

Over the past two months they had tested an automated learning loop where an agent scanned decision traces, drafted lessons, and opened PRs updating repo guidance for humans to approve. It turned up a few real catches while pumping weak one-off observations straight into standing rules.

Because the config was version-controlled, they rolled back the advisory rules without touching Atlas or the test harnesses. They kept the capability map and independent oracles, shut off automated lesson publishing, and parked new suggestions in a staging folder where nothing got promoted without demonstrated reuse and bounded scope. Policy changes kept independent review.

Over the next week, "new lessons added" on the tracker dropped to almost zero, because they had stopped counting rule churn as learning.

Ingrid stopped by on Friday and looked at the marked-up three-circle diagram taped to Elin's wall.

"When I said teach the organization to notice things," Ingrid said, "I pictured people picking up habits. I didn't think about how fast a machine could invent habits, or how slowly people could sort the good ones from the junk."

"I thought the third loop would eventually take me out of the second."

"Maybe pieces of it will. What do you actually know now?"

Elin rattled it off: a few solid strategic saves, better discovery in controlled runs, a string of busted experiments, and an unsolved problem keeping humans sharp enough to supervise.

"Less than you wanted," Ingrid said.

"Way less."

"More than last year?"

"Yes."

Jonas had two months left. Trying to talk him into staying wasn't a plan, and neither was hoping a smarter prompt would substitute for engineers who actually knew Atlas. Elin booked a Monday session with the team with no transformation slogan and no maturity ladder, just one line in the invite: *What do we need to be able to do next year that we can't do today?*

---
# Act IV — The Engineering System

## Chapter 22 — A Smaller Claim

*Month thirteen.*

Monday morning someone had drawn a fourth circle around the three on the wall, labeled *Human understanding*.

"Yours?" Elin asked Amir.

"Thought we needed another loop."

Nora stood in front of it. "Understanding isn't a fourth loop. If we don't know what a change does, execution, strategy, and learning all break."

Jonas wrote beneath the circle: *Whose understanding, of what, for which decision?*

They left the question up and narrowed the next six months to something defensible: test whether targeted changes to the engineering environment actually improve decisions on unfamiliar tasks, at a sane total cost, without eroding the team's ability to supervise and recover Atlas. Sofia signed off before the meeting ended.

Lea brought Meridian's remaining list: broader dispatch queries, stable latency at the second site, and no surprises during rollout. None of that could be traded away for process experiments.

Rasmus volunteered two of his modules, including ordinary bug fixes the earlier benchmark had skipped. "No forced rollout," he said. "If a rule doesn't pull its weight, my team drops it."

Elin agreed, with one rule: candidate and baseline runs kept the exact same verification gates, so nobody could fake speed by trimming safety checks.

Amir sketched a four-part architecture for the learning system: a trace extractor, a validation planner, a results tracker, and a staleness detector.

Sofia didn't look up from her notebook. "How many of those do you need before answering your next question?"

"None," he admitted.

They started with a single folder holding a plain manifest of active experiments (owner, hypothesis, current results, and a kill switch) run in isolated checkouts with zero extra production permissions. Anyone could propose an experiment; teams owned their local conventions; Nora and product or platform owners kept sign-off on safety and customer commitments. No automated report could edit policy.

Jonas asked what they were doing about his exit.

"Slowing down," Elin said. "We cut high-risk architectural changes through your last month and the month after. People pair with you on live debugging and real patches in the modules you know best, with no handover slide decks. And we write down which calls we can still own after you leave, and which ones get paused or escalated."

"You'll miss some targets," he said.

"I know."

"You'll have to tell Meridian."

"Already did."

Jonas pulled up his calendar and started moving meetings around.

## Chapter 23 — The Fire Drill

*Month fourteen.*

Nora called the drill on a Wednesday morning: two hours to diagnose a simulated production failure in a sandbox, zero live customer data, no requirement to ship a patch.

For the first forty-five minutes, AI explanations stayed off. The team had code, queries, decision notes, and normal diagnostic tools; after forty-five minutes they could turn anything on.

"The point isn't proving we can live without AI," Nora said. "It's finding out whether we can spot when it's feeding us nonsense."

The injected fault mimicked a stalled cleanup after a reader died without dropping its lease. Half the symptoms pointed at the scheduler; the actual bug lived in state lifetime management.

Amir chased the scheduler first. Rasmus found the ownership invariant in the capability map. Solveig, who had spent the year shipping features instead of carrying a pager, walked the state transitions and noticed the expected lease-release event never fired.

Thirty-eight minutes in, they had the right diagnosis and a shaky recovery plan. Two commands they discussed would have wiped state another live reader still needed, and the runbook was vague on when either was safe.

When they turned AI assistance on, its first take confidently blamed the scheduler. Amir pushed back with the state trace; the agent revised its analysis and landed on the right cause.

Nora stopped the clock once they had a safe recovery sequence, not when they guessed the bug.

In the debrief, Solveig glared at Jonas, who had sat silently through the whole thing. "You could've told us all of this last week."

"Sure. What would you have remembered?"

"Probably just the CLI command to run."

They rewrote the runbook to spell out the exact preconditions for safe recovery and added the failure mode to the training sandbox. From then on, engineers rotated through drills, read critical proposals before seeing the agent's recommendation, and spent real time tracing, modifying, and operating the engine.

They didn't try to make everyone an expert in everything. Every high-risk subsystem needed at least two people who could reason through its guarantees and run recovery; where coverage was thin, they documented the gap and throttled risky changes. It slowed the next sprint down, and it caught a dangerous runbook bug a slide-deck handover never would have surfaced.

Two Fridays later they took Jonas to lunch near the office and handed him a brand-new coffee mug. Before leaving, he spent an hour at the whiteboard with Amir going over open questions in state management.

At the elevator Elin told him she wished she'd listened sooner.

"You listened eventually," he said.

"Change your mind?"

"No. I want to build things again for a while."

At Monday's architecture review, Solveig sat in Jonas's old chair without thinking about it and pushed back on a claim in the latest agent proposal. Figuring out whether she was right took the rest of the morning.

## Chapter 24 — An Expiration Date

*Month fifteen.*

The scheduler note became their test case for keeping stored advice from rotting.

Amir wanted a formal rule language to express every lesson's preconditions so tooling could flag stale notes automatically.

Rasmus asked if Northstar actually had a formal spec for all the conditions under which its engineering advice held.

"Not yet."

"Then 'automatically' is doing a lot of heavy lifting."

Instead of building an ontology, they added plain-English validity bounds to a small batch of high-stakes recommendations: which runtime versions, traffic profiles, security assumptions, or commercial boundaries they relied on, and what change should trigger a fresh look.

One note now read:

> **Recommendation:** Reuse the interactive scheduling mechanism for new workloads with the same arrival and execution profile.
>
> **Scope:** Workloads in the measured envelope described in the linked benchmark; independent background-workload isolation remains required.
>
> **Reconsider when:** Arrival burstiness, task duration distribution, resource limits or the scheduler contract changes materially.
>
> **Status:** Supported for the first Meridian site; not established for a materially different workload.
>
> **Owner:** Runtime team. Review linked operational evidence at the next deployment expansion.

Some triggers were cheap to wire up: an interface version bump flagged linked notes during CI; a new workload profile flagged notes tied to the old one; a model upgrade queued model-specific prompts for retesting. Everything else stayed with the named human owner.

Superseded notes stayed in the archive, clearly separated from active guidance so old context couldn't masquerade as current policy. A month later Solveig caught an agent investigating slow lookups: it had found an old note warning against a compact hash index because the previous serialization layout was expensive to scan. Seeing the note marked superseded after a storage migration, the agent treated it as history, ran a quick benchmark on the new layout, and opened a human review for the format change.

"Six months ago it would've obeyed the note blindly or rewritten the disk format on its own," Solveig said.

Not every trigger worked. One broad dependency rule flagged twenty-nine unrelated notes on a routine package bump, and Rasmus refused to click through twenty-nine bogus warnings. They tightened the trigger, then turned it off by default until it stopped crying wolf.

At month's end Amir brought a chart showing active recommendations dropping week over week.

"Duplicates, vague rules, and advice whose assumptions already expired," he said. "We can actually defend what's left."

Elin told him to put that sentence in the report and leave the chart out.

## Chapter 25 — The Cost of Knowing

At the next Meridian review, Elin had to explain why an engineering team with fast coding tools had intentionally slowed down its architectural changes.

Petra listened, then asked if Meridian was paying Northstar to train its own engineers.

"You're paying for a schedule that includes the work required to run what we sell you," Elin said. "Before, we pretended that work didn't exist."

Petra wasn't thrilled, since her own leadership was tired of hearing about Northstar's internal process, so they settled on smaller, separately approved drops: expand dispatch coverage at the second site under the revised burst tests first, then roll out remaining query types one increment at a time, judged strictly on operational results.

Afterward Lea told Elin they'd burned goodwill that engineering philosophy wouldn't win back. "They're buying analytics, not our theory of how to learn."

"If we learn better, they get a better product."

"Maybe. They still need the product."

She had a point: hours spent tuning the engineering system were hours not spent shipping customer features.

At the monthly finance review, Sofia laid out the actual ledger. Direct agent spend had dropped since they killed the excess orchestration. Routine tasks still took slightly longer in parts of Atlas because of comprehension drills and stricter deployment checks, while better discovery had clearly prevented redundant rewrites on a handful of hard tasks.

No single ROI number existed. Nobody could measure the real cost of a subsystem that was never built, and prevented bugs leave no audit trail.

"So how do we decide whether to keep funding it?" Martin asked.

Sofia ticked through the criteria: accepted customer workloads, incidents and recovery times, total compute plus human hours, ongoing process overhead, and avoidable steering failures on comparable tickets. Complexity counts triggered reviews instead of scores, drills governed what could safely be delegated, and nobody got bonused for pushing human interventions to zero, where silence could just mean nobody was watching.

Rasmus asked if he could turn his wall screen back on. Elin said yes. It showed live customer acceptance workloads, open operational risks, and upcoming drops, with no leaderboard and no celebration animations.

A few weeks later a developer canceled a planned component after proving a small tweak to an existing module covered the requirement. Rasmus asked her to walk the room through her reasoning at the weekly meeting because two other engineers were about to modify that module. Everyone put their laptops down and listened.

## Chapter 26 — The Better Model

*Month sixteen.*

Northstar's model vendor announced a major release with big jumps on public coding benchmarks and offered early access.

Martin forwarded the email to Elin: *Does this kill our program?*

She forwarded it to Amir: *Good time to find out.*

They set up a four-way test: old model and new model, each running in a plain baseline repo setup and in Northstar's curated environment, with the same specs, commit, permissions, budgets, and verification gates. The plain setup had normal docs and tools; the curated one added the capability map, scoped reassessment guidance, and selected decision aids.

Solveig and an engineer from another team wrote twelve held-out tasks (eight with real structural reuse opportunities unmentioned in the prompt, four routine tickets where deep exploration would just waste time), stripping out any notes that gave answers away. They locked acceptance criteria in advance, ran all four setups from identical snapshots, repeated flaky cases separately, and reported primary runs instead of best-of-N cherries.

The results were messy:

| Primary-run observations | Previous model, conventional | Previous model, curated | New model, conventional | New model, curated |
| --- | ---: | ---: | ---: | ---: |
| Verified opportunities recognized and acted on, out of 8 | 3 | 6 | 5 | 7 |
| Tasks meeting acceptance conditions, out of 12 | 9 | 11 | 11 | 11 |
| Routine tasks with unnecessary substantial investigations, out of 4 | 0 | 1 | 0 | 1 |
| Median total measured task cost, indexed to previous conventional | 100 | 94 | 87 | 89 |

The new model in a plain repo nearly matched the old model in Northstar's curated setup. Model quality mattered a lot.

The curated environment still helped the new model spot two extra reuse opportunities on primary runs, yet it didn't raise overall acceptance passes on this small set, cost slightly more than plain runs, and showed plenty of variance on retries. Hardly a slam dunk.

In a follow-up run they dropped a rule telling agents to audit every existing operator module before adding a plan node. The newer model already checked on its own; keeping the rule just made it spin its wheels. They deleted it for the new config.

The capability map held up better. Both models leaned on it, and the newer model connected dots the older one missed, though an outdated link also tripped both models until a reviewer fixed it.

Amir stared at the table. "I wanted a cleaner answer."

"Like what?" Sofia asked.

"That our environment beats plain setups across the board."

"And if it doesn't?"

"Then we don't pretend it does."

They rolled the new model out gradually where correctness and cost made sense, making every model-specific prompt re-earn its keep while leaving safety gates untouched, and watched live work for six weeks.

Elin sent Martin the table, the caveats, and a one-line reply to his original email: *No. Though it kills a few of our instructions.*

## Chapter 27 — What We Own

*Month eighteen.*

At the mid-year board meeting, Elin didn't bring a staircase slide.

Meridian had approved expansion to several more sites, and the second warehouse had cleared its revised operational checks. Northstar's cash position was solid, even though revenue sat behind the original growth plan and Skerry hadn't come back. Meridian was stable enough that Martin was negotiating a renewal instead of putting out fires.

Elin walked through those numbers first, then presented the engineering changes and the mixed model-comparison table.

A board member broke in. "Are you saying the system learned?"

"I'm saying we stored some hard-won experience where both people and agents can find it, and we saw better calls in a few controlled tests and some live work."

"Without fine-tuning a model?"

"Same weights. Different engineering environment."

Sofia took the floor. Software is an asset because it does work for customers; automation cuts the cost of building it. Neither guarantees you build the right thing or avoid repeating old mistakes. Accumulated engineering capability, split across people's judgment, clean tests, discoverable architecture, and practices you keep re-checking, might be a third kind of asset.

"Can we put it on the balance sheet?" the chairman asked.

"Not from anything we've done," Sofia said. "I mean asset in the business sense, not accounting."

Elin showed three wins (a test harness that rejected plausible bugs, a capability map that surfaced existing code on an unfamiliar task, and a scoped scheduler note revised when traffic changed) and four failures: an overbuilt workflow that burned money, a leaky benchmark, stale scheduling advice that cost a service credit, and losing a principal engineer whose sign-off had drifted away from his understanding.

"We haven't proved this compounds forever," Elin said. "We haven't even proved every practice we kept pays for itself long-term."

Martin looked at the chairman. "Commercially, Atlas is a much better product, and we can change it without breaking Meridian. We didn't get there by doing less engineering. Eighteen months ago I was told we were eighty-six percent done. Now I can ask what a customer can actually run, under what limits, and what's still open."

The board approved continuing the capped program with budget and review guardrails.

On the way out, the chairman asked what human engineers would do if the program kept working.

Elin thought of Nora's drills, Solveig's counterexamples, Rasmus's pushback, Amir's clean reruns, and Jonas. "Define what matters, challenge green results that look too clean, and own the consequences when something breaks. Tooling helps with that. It can't take it off our hands."

Downstairs, she glanced at the engineering screen on her way to the door: one delayed rollout, one open risk in an experimental runtime, and live freshness numbers from Rotterdam. She left at five.

## Chapter 28 — One Red Light

The Monday after the board meeting, Solveig handed an agent the next reporting slice: a windowed count over a filtered outer join inside the existing memory limit. Eighteen months earlier, that ticket would have produced a shiny pull request before lunch.

The agent read the repo, checked the capability map, and flagged that the planned specialized component looked redundant. In an isolated checkout it tested extending the existing path against PostgreSQL and the reference interpreter, listed what the tests didn't cover, and proposed zero new production subsystems.

It also spotted a clash with an optimization running in another stream. Instead of guessing on shared state ownership, it named the contract and kicked the decision to the owning engineers while continuing on the independent parts.

Solveig reviewed the write-up Tuesday morning and didn't wave it through. Walking the execution path, she challenged an assumption about intermediate result lifetimes and constructed a case the test load missed. The agent ran her case and showed the extension blew the memory cap in that shape. They narrowed the claim, adjusted the plan, and re-ran until it held.

One leftover note in the trace flagged an advisory prompt that looked redundant under the new model. Amir queued it for the next eval pass rather than editing live rules off one anecdote.

At noon Elin walked past the test monitor and saw a red indicator in the experimental column.

Her stomach dropped on reflex. She asked Solveig what broke.

"The deliberately broken build," Solveig said. "The checker caught it."

The real candidate had passed; the red bar belonged to the negative control with a known bug injected on purpose.

Elin looked at it for a second, remembering the chairman's old staircase slide and how good it had felt to glance at a green screen and stop asking questions.

"What would make us rethink this design?" she asked.

Solveig walked her through the open query-composition risks and where the test load stopped. When Elin hit a step she didn't follow, she asked.

Her phone buzzed. Ada's swim meet was tomorrow evening; could she make it? Elin checked her calendar. There was an architecture review in that slot, on a module Solveig and Nora knew cold, with a clear decision boundary and an escalation path if commercial terms came up. She messaged them both, declined the meeting, and texted Ada back: *I'll be there.*

Northstar still had deadlines, bugs, arguments, and dead-end experiments. It still rented model intelligence from an outside vendor and relied on the people inside the building to know when to override it. Some stored advice would go stale; new models would make old prompts pointless; new customers would break assumptions nobody had written down yet. Every so often, though, a finished milestone left behind more than code: a sharper test, a cleaner map, a clearer trade-off, or a rule deleted before it turned to dead weight.

The negative-control check stayed red on the monitor, right where it belonged.

---

# Afterword — Engineering Judgment as Capital

## The premise

*The Green Build* is a work of fiction inspired by *The Phoenix Project* and by the technical essay [Self-steering software engineering: From autonomous coding to engineering judgment](https://gist.github.com/grove/d7fde3eeefa5ad815f6894c1dd2ee514) by GitHub user `grove` (version 5, consulted December 3, 2026). Northstar, Atlas, Meridian, Skerry, the characters, commercial terms, numbers, and later experiments are fictional. Chapter 3 draws its starting concept from a real SQL-engine experiment; none of the fictional company's later outcomes are empirical evidence.

In that real experiment, a coding agent questioned a planned milestone, found reusable work on earlier branches, composed an alternative in an isolated checkout, and checked it against multiple independent oracles, before an independent reviewer caught a flaw in the initial scale check. The essay explicitly leaves cumulative engineering capability, reliable unattended autonomy, and long-term economics open.

This novel explores that open question through a fictional company: how much engineering judgment can live in the environment around a model, where that breaks down, and what it costs to maintain.

## Three concurrent responsibilities

| Loop | Central question | Primary object of improvement |
| --- | --- | --- |
| Inner: execution | Are we implementing the intended behavior correctly? | Software |
| Outer: strategy | Given what we have discovered, is the current approach still appropriate? | Engineering strategy |
| Learning: capability | Can we make better engineering decisions on future tasks? | The engineering environment and its participants |

These overlap; they are neither sequential stages nor separate agent roles. One engineer working with one agent may cross all three in an hour. Extra orchestration has to earn its cost through observed failures and real stakes.

The framing draws on Chris Argyris and Donald Schön's organizational learning loops, systems thinking, the theory of constraints, and independent software verification, treating the engineering environment itself as a system whose changes need empirical checks.

## Four additional challenges

The story leaves four problems unresolved:

- **Knowledge decay.** Experience is conditional. Keeping advice without its underlying assumptions turns past wins into future outages. Separating historical context from active guidance and tying reviews to real preconditions helps, without solving it completely.
- **Credit assignment.** Live software work changes many variables at once. Controlled comparisons, held-out tasks, ablations, repeated runs, and longitudinal tracking improve signal, though never cleanly.
- **Concurrent autonomy.** Locally sensible changes can collide globally. Shared invariants, clear ownership, declared contract changes, bounded parallelism, and combined-state integration tests reduce clashes without centralizing everything.
- **Human comprehension.** Clear decision records do not substitute for engineers who can reason about invariants, challenge plausible output, and run recovery. Comprehension constrains all three loops rather than sitting beside them as a fourth process.

## The economics of the engineering environment

Projects accumulate code and automation. Whether they can also accumulate durable engineering judgment across repo structure, discoverability, independent tests, explicit constraints, coordination rules, reversible workflows, and human skill depends on full lifecycle cost: maintenance, context overhead, failed probes, review time, and displaced feature work.

Some practices transfer across models; others are temporary workarounds that become drag the day a better model lands. Deleting obsolete rules is part of maintenance. The Chapter 26 table is deliberately small and mixed: it illustrates how to test transfer (held-out tasks, matched baselines, independent checks, variance tracking), not a proven effect or ROI.

Accumulated experience is not automatically useful, and more autonomous decision-making is not automatically better engineering. An organization still has to stay capable of questioning its own rules and rejecting a green build that shouldn't pass.

---

*End of manuscript.*
