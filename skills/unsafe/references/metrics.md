# Engineering productivity metrics

Two ideas explain almost every bad metric here:

- **Goodhart's law:** a measure that becomes a target stops being a good measure. Anything easy to count is easy to inflate.
- **Software delivery is a team sport.** Throughput and quality are properties of the system (architecture, tooling, process, priorities), not sums of individual activity. Measuring individuals on activity punishes the people who review, mentor, unblock, and delete code.

## Contents

- What to measure instead
- Lines of code, commits, PRs, and tickets closed
- Velocity and story points as performance
- Utilization targets
- Individual developer scorecards
- Estimate accuracy and say/do ratios
- Coverage percentage targets
- Bug counts as KPIs
- AI vanity metrics
- DORA metrics as targets and leaderboards
- Hours and presence

## What to measure instead

Use a small set that spans different dimensions, at team or system level, and read them together:

- **DORA delivery metrics:** deployment frequency, lead time for changes, change failure rate, and failed deployment recovery time (DORA has since added rework rate). They capture throughput and stability together, so gaming one shows up in the other.
- **Flow metrics:** cycle time, work in progress, throughput, and flow efficiency (active time ÷ total elapsed time). These show where work waits.
- **SPACE** (Forsgren, Storey, et al., 2021): Satisfaction and well-being, Performance, Activity, Communication and collaboration, Efficiency and flow. Its central advice: pick metrics from at least three dimensions, pair system data with survey data, and never use activity alone.
- **Developer experience** (Noda, Storey, Forsgren, Greiler, 2023): feedback loops, cognitive load, flow state. Measured mostly by asking developers.
- **Outcomes:** what changed for users and the business — adoption, retention, revenue, cost, reliability against SLOs.

Metrics are for the team to improve its own system. The moment they feed individual performance reviews or cross-team rankings, they start lying.

## Lines of code, commits, PRs, and tickets closed

- **Looks like:** dashboards of commits or PRs per developer; "tickets closed per sprint" as a goal; LoC cited as output.
- **Why it's outdated:** these count activity, not value. More code is a cost. The best change is often a deletion. Each is trivially gamed by splitting work smaller, and AI assistants make volume nearly free, which removes whatever weak signal these had.
- **Instead:** team-level DORA and flow metrics plus outcomes. Activity counts are acceptable only as one SPACE dimension among several, in aggregate, for spotting anomalies (a team whose PR flow has stopped is worth a conversation).
- **First step:** remove individual names from the dashboard and add lead time and change failure rate beside the counts.

## Velocity and story points as performance

- **Looks like:** comparing velocity across teams; "increase velocity 20%" as a goal; points in performance reviews; converting points to hours or dollars.
- **Why it's outdated:** points are a relative, team-local planning aid with no unit. Targets inflate estimates instantly; comparison is meaningless.
- **Instead:** if a team finds points useful for its own planning, leave them there. For forecasting use throughput (items finished per week) and cycle time, with ranges or Monte Carlo simulation. For performance use delivery and outcome metrics.
- **First step:** stop reporting velocity outside the team.

## Utilization targets

- **Looks like:** "everyone should be 100% allocated"; resource-utilization reports; people assigned 40/30/30 across three projects; concern when anyone looks idle.
- **Why it's outdated:** queueing theory. As utilization approaches 100%, wait times rise steeply; a fully busy system cannot absorb variation, so everything queues. Busy people, slow work. Context switching across projects makes it worse.
- **Instead:** optimize the flow of work, not the busyness of people. Limit work in progress, keep slack for unplanned work and improvement, measure flow efficiency and cycle time.
- **First step:** measure how long a typical item waits versus how long it is actively worked on. The ratio is usually startling.

## Individual developer scorecards

- **Looks like:** per-engineer productivity scores; stack ranking by activity; keystroke, commit-time, or "active hours" monitoring; leaderboards.
- **Why it's outdated:** it measures what is visible rather than what matters, discourages collaboration, and destroys the trust that honest data depends on. Engineers who make everyone around them faster score worst.
- **Instead:** system metrics at team level. Assess individuals the way good managers always have: through the work, peer feedback, and impact, in context.
- **First step:** ask what decision the scorecard informs, and whether a team-level view would inform it better.

## Estimate accuracy and say/do ratios

- **Looks like:** "commitment reliability" KPIs; teams graded on delivering exactly what they planned; variance reports of estimate versus actual.
- **Why it's outdated:** it rewards padding and sandbagging, and penalizes responding to what was learned mid-flight. A team that hits 100% of commitments is not being ambitious or is not being honest.
- **Instead:** probabilistic forecasts from historical throughput; small work items so estimates matter less; judging plans by outcomes achieved.
- **First step:** replace the single-date commitment with a range and a confidence level.

## Coverage percentage targets

- **Looks like:** "80% coverage or the build fails"; coverage on an executive dashboard.
- **Why it's outdated:** coverage shows which lines ran, not whether anything was checked. Targets produce assertion-free tests and tests of trivial code. Useful as a signal of untested areas; harmful as a goal.
- **Instead:** look at coverage of changed lines in review as a prompt for discussion; use mutation testing where test quality matters; track escaped defects and change failure rate, which are what tests are for.
- **First step:** switch the gate from a global percentage to "coverage must not drop on changed code", and treat it as advisory.

## Bug counts as KPIs

- **Looks like:** testers rewarded per bug found; developers penalized per bug; defect-density targets.
- **Why it's outdated:** it creates arguments about what counts as a bug, pits roles against each other, and discourages reporting.
- **Instead:** change failure rate, escaped defects that affected users, time to detect and to restore, and SLO attainment.

## AI vanity metrics

- **Looks like:** "% of code written by AI"; suggestion acceptance rate; tokens consumed; licenses activated; usage leaderboards.
- **Why it's outdated:** these are adoption and volume measures presented as productivity. They reward generating code, and generating code was rarely the bottleneck.
- **Instead:** the same outcome metrics as before AI: lead time, change failure rate, rework, cycle time, developer experience, and business outcomes, compared before and after. Adoption data is useful for finding where enablement is needed, not as a goal. See also [ai.md](ai.md).
- **First step:** baseline delivery metrics before a rollout so there is something to compare against.

## DORA metrics as targets and leaderboards

A modern anti-pattern: good metrics, used badly.

- **Looks like:** ranking teams by deployment frequency; "become Elite by Q4" as an OKR; DORA metrics per individual.
- **Why it's a problem:** Goodhart again. Deploy counts get padded with no-op releases; incidents go unrecorded to protect change failure rate. Teams with different contexts are not comparable.
- **Instead:** each team tracks its own trend, uses the four together, and uses them to find its constraint. DORA's own guidance says the same.

## Hours and presence

- **Looks like:** long hours praised as commitment; badge-swipe or online-status tracking; crunch as a plan.
- **Why it's outdated:** hours are an input. Sustained overtime lowers quality and raises attrition, and the Agile Manifesto named sustainable pace as a principle in 2001.
- **Instead:** outcomes and flow; attention to developer satisfaction and burnout as leading indicators.
