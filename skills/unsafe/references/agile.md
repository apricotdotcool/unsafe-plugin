# Agile in name only

"Agile" that is really waterfall keeps the vocabulary (sprints, stories, standups) and drops the substance (frequent delivery, feedback, adaptation, trust). The test is never which ceremonies a team runs. The test is the Agile Manifesto's own principles.

## Contents

- The twelve principles as a diagnostic
- Water-Scrum-fall
- Fixed scope, date, and budget
- PI planning and scaling frameworks
- Feature factories and dated roadmaps
- Estimation theater
- Sprint commitments as contracts
- Ceremony cargo cults
- A definition of done that stops short of production
- Progress by status report
- Tech-debt sprints and permission to refactor
- Crunch

## The twelve principles as a diagnostic

Paraphrased from agilemanifesto.org/principles.html, each with the question to ask of a process:

| # | Principle | Diagnostic question |
|---|---|---|
| 1 | Satisfy the customer through early and continuous delivery of valuable software | When did a real user last get something new? |
| 2 | Welcome changing requirements, even late | What happens when a requirement changes mid-quarter — a conversation or a change request? |
| 3 | Deliver working software frequently, weeks rather than months, preferring the shorter timescale | How often does software reach production? |
| 4 | Business people and developers work together daily | Can a developer talk to the person who wants the feature, today? |
| 5 | Build projects around motivated individuals; give them support and trust | Who decides how the work is done? |
| 6 | Direct conversation is the most effective way to convey information | Is information passed through documents and ticket fields, or by people talking? |
| 7 | Working software is the primary measure of progress | Is progress reported as shipped software or as percent complete? |
| 8 | Sustainable pace, indefinitely | Is there a crunch before every release? |
| 9 | Continuous attention to technical excellence and good design | Does refactoring need permission? |
| 10 | Simplicity — maximizing the amount of work not done | Does anything ever get cut or deleted from the backlog? |
| 11 | The best architectures, requirements, and designs emerge from self-organizing teams | Are designs handed down or worked out by the team? |
| 12 | The team regularly reflects and adjusts its behavior | What changed because of the last retrospective? |

When flagging a fake-agile practice, name the principle it violates. It is more persuasive than "that's not agile".

## Water-Scrum-fall

- **Looks like:** requirements and design signed off up front; "development sprints" in the middle; a test phase and a big release at the end; "sprint 0" lasting months; sprints numbered against a fixed project plan.
- **Why it's outdated:** it is waterfall with two-week status intervals. Nothing reaches users until the end, so nothing is learned until the end. Violates principles 1, 2, 3, and 7.
- **Instead:** thin vertical slices that go to production every iteration; requirements discovered and refined continuously with users; testing and deployment inside the iteration.
- **First step:** pick one slice that can reach real users in two weeks, end to end, and ship it.

## Fixed scope, date, and budget

- **Looks like:** annual planning that locks a project's scope, deadline, and cost; change requests to alter scope; projects funded, staffed, then disbanded.
- **Why it's outdated:** it fixes all the variables at the moment of least knowledge. The plan becomes the goal, and delivering the plan replaces delivering value. Violates principle 2.
- **Instead:** fund long-lived product teams against outcomes; fix time and cost if needed and let scope flex; review investment frequently against real results rather than annually against a plan.
- **Still legitimate:** real external dates (regulation, contracts, events). Fix the date, keep scope negotiable, and deliver incrementally so there is something shippable well before it.
- **First step:** for the next initiative, state the outcome and the budget, and deliberately leave the feature list open.

## PI planning and scaling frameworks

- **Looks like:** quarterly big-room planning that commits teams to 8–12 weeks of features; dependency boards covered in string; release train engineers; layers of roles and ceremonies coordinating dozens of teams; "we're agile, we do SAFe".
- **Why it's outdated:** it manages dependencies instead of removing them, and commits a quarter of scope in advance, which is a three-month waterfall. The coordination overhead is the cost of an architecture and org design that forces teams to wait on each other. Violates principles 2, 3, and 11.
- **Instead:** descale. Reduce dependencies so teams can deliver independently: stream-aligned teams with clear ownership, platform teams offering self-service, loosely coupled architecture (*Team Topologies*, Skelton and Pais). Align on outcomes and let teams plan continuously. DORA's research finds loosely coupled teams and architecture to be among the strongest predictors of delivery performance.
- **Still legitimate:** occasional cross-team alignment on goals and known collisions is useful. The problem is scope commitment and permanent dependency management, not people talking.
- **First step:** take the dependency board from the last planning event and ask of the three most common dependencies: what would let this team do that itself?

## Feature factories and dated roadmaps

- **Looks like:** roadmaps that are lists of features with delivery dates; product owners who relay stakeholder requests into tickets; success defined as shipping; nobody checks whether a shipped feature was used.
- **Why it's outdated:** output is measured, outcome is assumed. Teams have no room to find a cheaper or better solution because the solution was specified. Violates principles 1, 4, and 10.
- **Instead:** outcome-based roadmaps (problems to solve and measures to move; now / next / later rather than dates); empowered product teams doing continuous discovery with users (Cagan, Torres); instrumentation to learn what shipped features actually did.
- **First step:** for each item on the roadmap, write down the outcome it is supposed to produce and how anyone would know.

## Estimation theater

- **Looks like:** hours-long planning poker; estimates in hours for work months away; points converted to days; re-estimating to make the plan fit; estimates treated as promises.
- **Why it's outdated:** precision is being manufactured from uncertainty, at real cost in meeting time, and then used as a commitment.
- **Instead:** slice work small enough that items are roughly similar; forecast from historical throughput with ranges; spend estimation effort only where a decision depends on it.
- **Still legitimate:** rough sizing to decide whether something is worth doing at all, and the conversation estimation provokes when it exposes different understandings.
- **First step:** check whether simply counting items forecasts as well as summing points. It usually does.

## Sprint commitments as contracts

- **Looks like:** carry-over treated as failure; velocity targets; burndown charts reviewed by management; scope locked for the sprint even when priorities change.
- **Why it's outdated:** a forecast has been turned into a promise, which produces padding, hidden work, and quality shortcuts at sprint end. The Scrum Guide itself replaced "commitment" with "forecast" in 2011.
- **Instead:** a sprint goal (an outcome) rather than a fixed list; or continuous flow with WIP limits where sprints add nothing.
- **First step:** write the next sprint's goal as one sentence about a user or business result.

## Ceremony cargo cults

- **Looks like:** standups where each person reports status to a manager; retrospectives that produce no change; sprint reviews with no stakeholders or no working software; a Scrum Master who mostly administers the ticket tracker; a central "agile office" mandating identical process for every team; ticket workflows with a dozen states.
- **Why it's outdated:** the rituals remain and their purpose is gone. Violates principles 5, 11, and 12.
- **Instead:** keep only what serves its purpose. Standup is for the team to coordinate today's work, often by walking the board right to left. A retro yields one change the team actually makes. A review shows working software to someone who can react. Teams own and adapt their process.
- **First step:** ask of each recurring meeting what decision or change it produced last time. Cancel one.

## A definition of done that stops short of production

- **Looks like:** "done" means code complete or merged; separate "dev done", "QA done", "done done"; stories closed before release.
- **Why it's outdated:** work that is not in users' hands has delivered nothing and has taught nothing; partially done work hides risk. Violates principle 7.
- **Instead:** done means in production, observable, and (for features) switched on for at least some users.

## Progress by status report

- **Looks like:** red/amber/green status decks; percent complete; Gantt charts; steering committees reviewing slides; "watermelon" projects that are green outside and red inside.
- **Why it's outdated:** reports measure conformance to plan, and they are written by people with reasons to be optimistic. Violates principle 7.
- **Instead:** demonstrate working software; let stakeholders see live delivery and outcome metrics; discuss risks and decisions rather than colors.

## Tech-debt sprints and permission to refactor

- **Looks like:** refactoring written up as stories for the product owner to prioritize; a "tech debt sprint" each quarter; "we'll clean it up after launch".
- **Why it's outdated:** it frames quality as optional scope to be traded, so it loses. Violates principle 9.
- **Instead:** refactoring as part of every change, inside normal work; larger technical investments planned and justified like any other, with an explicit capacity allocation the team controls.

## Crunch

- **Looks like:** overtime before every release; "death march"; heroics celebrated at the launch party.
- **Why it's outdated:** it is the symptom of fixed scope and date with late integration, and it trades next quarter's quality and retention for this quarter's date. Violates principle 8.
- **Instead:** smaller batches, flexible scope, and continuous delivery, so no single date carries that much weight.
