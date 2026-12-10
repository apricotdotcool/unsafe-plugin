# Change and release

The common thread: every practice here assumes a deploy is a rare, large, dangerous event, then adds process that makes deploys rarer, larger, and more dangerous. The modern position, backed by a decade of DORA research, is that speed and stability improve together: small changes shipped often are easier to review, test, and reverse.

## Contents

- Change advisory boards (CAB)
- Change windows and deploy freezes
- Manual testing phases
- Big-bang and calendar-scheduled releases
- Long-lived branches
- Hardening sprints and pre-release code freezes
- Manual deployments
- Environment ladders and shared staging
- Deploy coupled to release
- Slow, blocking code review

## Change advisory boards (CAB)

- **Looks like:** a weekly meeting that approves production changes; change requests filed days ahead; approvers who have not read the code; every change classed "normal" regardless of risk.
- **Why it's outdated:** the approvers have the least context of anyone involved, so the review is theater. The queue delays changes, delayed changes pile into bigger batches, and bigger batches fail more. *Accelerate* (Forsgren, Humble, Kim) found external change approval correlated with slower lead time, lower deploy frequency, and slower restore, with no improvement in change failure rate — worse than no approval process at all. DORA's 2019 report found the same for heavyweight approval.
- **Instead:** peer review at commit time plus automated pipeline checks as the approval of record. Classify by risk: pre-authorize routine changes (ITIL 4 calls these *standard changes*, and renamed the whole practice "change enablement"). Limit blast radius with canaries and feature flags rather than debate. Save human deliberation for changes that are novel and hard to reverse.
- **Still legitimate:** broadcasting upcoming changes so teams are not surprised (notification, not a gate); real deliberation over rare high-stakes events such as a datacenter move or a core database engine upgrade.
- **First step:** get one category of low-risk change (config, copy, dependency patch) pre-approved as a standard change. Compare failure rates of CAB-reviewed changes against the rest and bring that data to the CAB.

## Change windows and deploy freezes

- **Looks like:** "production deploys Tuesday and Thursday 10pm–2am"; weekend releases; quarter-end or holiday freezes; "no-deploy Fridays" as policy.
- **Why it's outdated:** windows exist because deploys cause downtime or fear. They concentrate risk into large batches at the hours when the fewest people are awake to notice problems. Freezes build a backlog, and the first release after the thaw is the riskiest of the year.
- **Instead:** make deploys boring. Zero-downtime techniques (rolling, blue/green, canary), expand/contract schema migrations, feature flags to separate deploy from release, automatic rollback on SLO regression. Then deploy small changes during working hours, when the people who wrote them are at their desks.
- **Still legitimate:** maintenance that truly needs downtime on legacy systems; a narrow, time-boxed restriction on risky change classes during a peak business event; changes that require customer notice by contract. Treat each as debt to pay down, not a permanent rule.
- **First step:** find out what specifically makes a daytime deploy scary (downtime? no rollback? no monitoring?) and fix that one thing for one service.

## Manual testing phases

- **Looks like:** a "QA phase" or "regression cycle" lasting days or weeks; test cases in spreadsheets; a separate QA team that receives builds; UAT sign-off before every release; a "code complete" milestone.
- **Why it's outdated:** feedback arrives long after the code was written, when it is most expensive to fix. The manual suite grows with every feature, so the phase gets longer or coverage gets thinner. Quality becomes another team's job.
- **Instead:** automated tests written alongside the code and run on every commit; a test pyramid weighted toward fast tests; contract tests between services; per-PR preview environments; verification in production through canaries, synthetic checks, and observability. Testers move to exploratory testing, test strategy, and testability, continuously rather than in a phase. AI agents are well suited to writing and maintaining regression tests and to driving UI checks that used to need a person.
- **Still legitimate:** exploratory testing, usability studies, accessibility checks with assistive technology, hardware-in-the-loop testing, and formal validation where a regulator requires it (automate the evidence even then).
- **First step:** stop adding cases to the manual suite. Automate the ten most frequently repeated cases and run them in CI.

## Big-bang and calendar-scheduled releases

- **Looks like:** quarterly or monthly releases; "release trains" that ship whatever is on board; release notes spanning hundreds of changes; go/no-go meetings; all-hands release nights.
- **Why it's outdated:** a release with 300 changes has 300 suspects when it breaks. Finished work waits weeks to deliver value or learning. Missing the train costs a full cycle, so half-finished work gets rushed aboard.
- **Instead:** continuous delivery: every change that passes the pipeline is releasable, and most go out within a day. Use feature flags and progressive rollout for timing; let marketing launch dates govern when a flag flips, not when code ships.
- **Still legitimate:** software customers install themselves, firmware, and app-store review cycles impose real cadences. Even then, keep trunk releasable and release internally or to beta rings continuously.
- **First step:** halve the release interval, and count what breaks. It will be the things worth automating.

## Long-lived branches

- **Looks like:** GitFlow with `develop` and release branches; feature branches open for weeks; "merge day"; a release branch that receives cherry-picks for months.
- **Why it's outdated:** integration is deferred, so conflicts and incompatibilities surface late and all at once. DORA's research consistently links trunk-based development (short-lived branches, merged at least daily) with better delivery performance.
- **Instead:** trunk-based development. Branches that live hours to a day or two, incomplete work hidden behind flags, branch by abstraction for large refactors.
- **Still legitimate:** maintaining multiple supported versions of shipped software requires release branches. Open-source projects taking outside contributions use longer-lived forks by necessity.
- **First step:** set a team norm that no branch lives more than two days, and see which work items are too big to fit.

## Hardening sprints and pre-release code freezes

- **Looks like:** a "stabilization" or "hardening" sprint before release; a code freeze while QA catches up; bug-bash week.
- **Why it's outdated:** it is an admission that work called done was not done. Quality is being inspected in at the end rather than built in.
- **Instead:** a definition of done that includes tested, integrated, and deployable; trunk kept releasable at all times; bugs fixed when found.
- **First step:** list what the last hardening sprint actually fixed and move each category into the definition of done.

## Manual deployments

- **Looks like:** a deploy runbook with numbered steps; someone SSHes in and runs scripts; one or two people who "know how to do the release"; deployment tickets to another team.
- **Why it's outdated:** manual steps are slow, vary by person, leave poor audit trails, and make deploys scary enough that people avoid them.
- **Instead:** a pipeline that is the only path to production; declarative, versioned deployment (infrastructure as code, GitOps); rollback as a single tested action.
- **First step:** script the runbook as-is, steps and all, then run the script from CI.

## Environment ladders and shared staging

- **Looks like:** dev → test → UAT → pre-prod → prod with manual promotion; "who is using QA2?"; an environment booking calendar; staging that differs from production in ways everyone has learned to work around.
- **Why it's outdated:** each rung adds wait time, and none of them is production. Shared environments serialize teams and drift from reality.
- **Instead:** ephemeral environments per pull request; one pre-production stage at most; confidence gained in production through progressive delivery, flags, and observability.
- **Still legitimate:** a stable integration environment for external partners; environments that mirror regulated production data-handling boundaries.
- **First step:** measure how long a change sits in each environment waiting rather than being tested.

## Deploy coupled to release

- **Looks like:** code ships the moment the feature launches; launches wait for deploy slots; long-lived branches used to "hold" a feature.
- **Why it's outdated:** it ties a technical event to a business event, making both riskier and forcing big batches.
- **Instead:** deploy continuously with features dark; release by flipping a flag for a percentage, a cohort, or everyone. Clean up flags after rollout so they do not become their own debt.
- **First step:** put the next medium-sized feature behind a flag and merge it incrementally.

## Slow, blocking code review

Code review itself is not outdated. Its degraded form is.

- **Looks like:** pull requests waiting days; thousand-line diffs; two mandatory approvers for every change including typo fixes; reviewers checking style a linter could enforce.
- **Why it's outdated:** review latency is frequently the largest part of lead time. Large diffs get rubber-stamped, so the gate adds delay without adding safety.
- **Instead:** small pull requests; automation (formatters, linters, type checks, tests, AI review) as the first pass so humans focus on design, intent, and risk; pairing as review-in-advance; risk-based policy such as Ship / Show / Ask (Rouan Wilsenach) where trivial changes merge without blocking.
- **Still legitimate:** independent review as a compliance control. Keep it, and make it fast by keeping changes small.
- **First step:** track time-to-first-review and PR size for a month; set a team norm for both.
