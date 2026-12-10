# Operations, reliability, and team structure

Two themes. In operations: failure is normal in complex systems, so the goal shifts from preventing every failure to detecting and recovering quickly and learning each time. In organization: how teams are drawn determines how software is shaped and how fast it moves (Conway's law), so handoffs and shared dependencies are design defects, not facts of life.

## Contents

- The dev/ops wall
- The "DevOps team" silo
- Ticket-ops infrastructure
- Snowflake servers
- Blame postmortems and single root causes
- Uptime-only reliability goals
- Threshold alerting and dashboard watching
- Annual disaster-recovery tests
- Hero culture
- Project teams and "resources"
- Component and specialist-gate teams
- Microservices by default
- Slow feedback loops accepted as normal

## The dev/ops wall

- **Looks like:** developers build, a separate operations team deploys and runs; developers have never been paged; operations learns about changes at handover.
- **Why it's outdated:** the people who can fix problems do not feel them, and the people who feel them cannot fix them. Incentives pull apart: one side is paid for change, the other for stability.
- **Instead:** teams own their services in production ("you build it, you run it"), supported by a platform that makes that practical and by SRE or operations specialists who enable rather than absorb the work. Shared on-call with sane load.
- **Still legitimate:** specialist operation of shared infrastructure and platforms. The point is that service teams carry the consequences of their own changes.
- **First step:** put developers of one service on its on-call rotation alongside operations.

## The "DevOps team" silo

- **Looks like:** DevOps as a team name or job title; that team owns all pipelines and infrastructure and works a ticket queue from developers.
- **Why it's outdated:** DevOps was a movement to remove the wall between two groups. Renaming the operations team, or adding a third group between the two, rebuilds it.
- **Instead:** a platform team that treats internal developers as customers and offers self-service products (pipelines, environments, observability, golden-path templates), measured by adoption and developer experience. *Team Topologies* describes the pattern.
- **First step:** list the ten most common tickets the team receives and turn the top one into a self-service capability.

## Ticket-ops infrastructure

- **Looks like:** a ticket and a multi-day wait for a database, a DNS record, a firewall rule, an environment.
- **Why it's outdated:** every request is a queue; the cumulative wait dominates lead time and encourages hoarding and workarounds.
- **Instead:** self-service through infrastructure as code and platform APIs, with guardrails and policy checks applied automatically; changes proposed as pull requests.

## Snowflake servers

- **Looks like:** hand-configured hosts; fixes applied over SSH; nobody dares rebuild a machine; configuration known only by inspecting the box.
- **Why it's outdated:** unreproducible systems cannot be reliably recovered, scaled, audited, or tested.
- **Instead:** infrastructure as code, immutable images or containers, environments rebuilt from source, no manual changes in production.
- **First step:** capture one server's configuration in code and prove a replacement can be built from it.

## Blame postmortems and single root causes

- **Looks like:** "root cause: human error"; the fix is retraining or a new approval step; a "five whys" that ends at a person; people reluctant to report near misses.
- **Why it's outdated:** complex-system failures have multiple contributing factors, and operator actions are symptoms of system design. Blame stops learning because people stop telling the truth. Each new approval step becomes tomorrow's scar tissue.
- **Instead:** blameless post-incident reviews that ask how the situation made sense to the people in it, identify contributing factors, and change the system (tooling, guardrails, signals). Share the write-ups widely.
- **First step:** in the next review, ban the phrase "human error" and ask what made the error easy to make and hard to notice.

## Uptime-only reliability goals

- **Looks like:** "five nines" declared for everything; mean time between failures as the headline; any outage treated as unacceptable; reliability work and feature work in permanent conflict.
- **Why it's outdated:** availability measured from the server's side misses what users experience, perfection is unaffordable, and a zero-failure goal pushes teams toward change avoidance.
- **Instead:** service level objectives defined on user-visible behavior, with error budgets that make the reliability/velocity trade-off explicit (Google's SRE practice). Invest in fast detection and recovery. Treat a mean time to recovery figure with care, since incident durations vary too widely for an average to say much; look at distributions and trends.
- **First step:** define one SLO for the most important user journey and see how the last quarter measured against it.

## Threshold alerting and dashboard watching

- **Looks like:** alerts on CPU, memory, and disk thresholds; hundreds of alerts a week, most ignored; a NOC watching wall displays; debugging limited to predefined dashboards.
- **Why it's outdated:** cause-based alerts fire when nothing is wrong for users and stay silent when something is. Alert fatigue hides the real ones.
- **Instead:** page on symptoms (SLO burn rate); make every page actionable and tied to a runbook or automation; invest in observability (structured events, traces, high-cardinality data) so unfamiliar problems can be investigated, not just known ones recognized.
- **First step:** review last month's pages and delete or demote every alert that led to no action.

## Annual disaster-recovery tests

- **Looks like:** a yearly tabletop exercise; backups that have never been restored; failover procedures last run years ago.
- **Why it's outdated:** recovery capabilities decay unless exercised, and a plan that has not been run is a hypothesis.
- **Instead:** routine, automated restore tests; regular game days; failover as a normal operation; chaos experiments once the basics are solid.
- **First step:** restore last night's backup into a scratch environment and time it.

## Hero culture

- **Looks like:** the same few people fix every incident; praise for all-nighters; critical knowledge held by one person; chronic on-call overload.
- **Why it's outdated:** it hides systemic problems behind individual effort until those individuals leave or burn out.
- **Instead:** reward making heroics unnecessary. Automate toil, spread knowledge through pairing and rotation, cap on-call load, and treat repeated manual saves as defects in the system.

## Project teams and "resources"

- **Looks like:** people called resources; individuals split across several projects by percentage; teams assembled per project and disbanded at the end; nobody owns the software afterward.
- **Why it's outdated:** teams take time to become effective, context switching is expensive, and software without a long-term owner decays.
- **Instead:** stable, long-lived, cross-functional teams that own a product or service through its life. Bring work to teams rather than people to work.

## Component and specialist-gate teams

- **Looks like:** a frontend team, backend team, database team, and QA team, with every feature crossing all four; DBAs who must approve each schema change; requests queued between them.
- **Why it's outdated:** each boundary is a handoff and a queue, and no team can deliver value alone.
- **Instead:** stream-aligned teams with the skills to deliver end to end; specialists who enable teams and build self-service tooling (automated migration checks instead of a manual approval) rather than gate each change.
- **Still legitimate:** deep specialists and complicated-subsystem teams where the expertise is truly rare. Have them serve through platforms and consulting, not approval queues.

## Microservices by default

A newer cargo cult.

- **Looks like:** a small team running dozens of services; services that must deploy together; a new product started as a distributed system "for scale".
- **Why it's a problem:** it buys the operational cost of distribution without the benefit, which is independent deployability for independent teams. The result is often a distributed monolith.
- **Instead:** start with a well-structured modular monolith; extract services when team boundaries or real scaling needs call for it; align service boundaries with team boundaries.

## Slow feedback loops accepted as normal

- **Looks like:** hour-long CI; flaky tests everyone reruns; days to set up a development environment; a week before a new hire's first commit.
- **Why it's outdated:** feedback speed bounds how fast anyone, human or agent, can work. Slow loops were always costly; with AI agents iterating many times per task they are the limiting factor.
- **Instead:** treat developer experience as a product. One-command setup, CI measured and budgeted (minutes, not hours), flaky tests quarantined and fixed, the same commands working locally and in CI.
- **First step:** measure CI duration and flake rate, publish them, and set a budget.
