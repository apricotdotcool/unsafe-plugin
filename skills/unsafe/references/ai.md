# AI in engineering

AI amplifies the system it lands in. Teams with fast tests, small batches, good docs, and automated pipelines get large gains from agents, because agents can verify their own work and changes flow. Teams without those get more code piling up in front of the same bottlenecks. DORA's 2024 and 2025 research supports this: AI adoption on its own did not reliably improve delivery, and instability rose where batch sizes grew; the 2025 report describes AI as an amplifier of existing strengths and weaknesses.

There are two ways to be outdated here. **Under-use**: treating a capable agent as a typing aid. **Over-trust**: shipping whatever it produces. Flag both. This field moves quickly, so prefer current vendor documentation over memory for specifics about any tool's capabilities.

## Contents

- Agents used only as code completion
- Blanket bans and no sanctioned tools
- Unverified AI output
- Human review as the only check
- Speeding up coding when coding is not the constraint
- Context starvation
- Approve-every-step supervision
- One agent, one chat, one task at a time
- Process built on human-speed assumptions
- Knowledge kept in individual heads
- Premature headcount math
- AI vanity metrics

## Agents used only as code completion

- **Looks like:** AI use means inline suggestions in the editor; "we rolled out an AI assistant" equals autocomplete licences; chat used to ask questions whose answers are then typed in by hand.
- **Why it's outdated:** it uses a system that can plan, edit across a codebase, run commands, read failures, and iterate as a faster keyboard. Completion optimizes typing, which was never the slow part.
- **Instead:** delegate whole tasks with a way to check the result: implement a feature against tests, fix a failing build, perform a migration across many files, upgrade a dependency, investigate a bug from logs, write the tests for a module, review a pull request, draft the incident timeline. The human role moves to specifying intent, supplying context, and judging results.
- **First step:** pick a well-specified, well-tested chore (a dependency upgrade, a flaky test) and hand the entire thing to an agent, including running the tests.

## Blanket bans and no sanctioned tools

- **Looks like:** "AI tools are prohibited pending review", for a year; no approved option, so people paste code into personal accounts.
- **Why it's outdated:** it does not stop use, it hides it, and removes any control over where data goes.
- **Instead:** sanction tools with appropriate enterprise terms; set rules by data classification and risk tier rather than one rule for everything; put guardrails in tooling (managed settings, permission policies, secret scanning) rather than in a memo.
- **Still legitimate:** real restrictions for classified, export-controlled, or contractually restricted code. Scope them to that code.
- **First step:** find out what people are already using, and approve the safest version of it.

## Unverified AI output

The mirror-image failure, and equally worth flagging.

- **Looks like:** generated code merged because it looks plausible; agents working in repos with no tests, types, or linting; nobody ran it; "it compiled".
- **Why it's a problem:** agents are fluent and can be confidently wrong. Without an automatic check there is no feedback loop for the agent and no safety net for the team.
- **Instead:** give the agent the means to verify: a fast test suite, type checker, linter, a way to run the app and look at it. Ask for tests with the change. Keep the same pipeline gates for human and AI changes. Good engineering practice is what makes agents safe to use at speed.
- **First step:** make "run the tests" a single documented command that works from a clean checkout.

## Human review as the only check

- **Looks like:** agents producing large pull requests faster than anyone can read them; review queues growing; reviewers skimming and approving.
- **Why it's outdated:** code generation scaled and review did not. An unread approval is not a control.
- **Instead:** keep batches small (ask agents for a series of small changes, not one large one); strengthen automated checks; use AI review as a first pass; focus human attention on intent, design, and risk; keep the author accountable for understanding what they submit.
- **First step:** set a PR size norm that applies regardless of who or what wrote the code.

## Speeding up coding when coding is not the constraint

- **Looks like:** large investment in code generation while changes still wait days for review, a week for QA, and a fortnight for a release window.
- **Why it's outdated:** theory of constraints: improving a step that is not the bottleneck does not improve the system. It just grows the queue in front of the bottleneck.
- **Instead:** map where lead time actually goes, then aim AI at the constraint: test generation, review assistance, migration and upgrade toil, pipeline failure triage, incident investigation, documentation, requirements clarification. And remove the queue-creating practices in [change-and-release.md](change-and-release.md).
- **First step:** time one change from commit to production and mark how much of that was someone typing.

## Context starvation

- **Looks like:** conventions that live in people's heads; setup that takes a day and a colleague; no agent instruction files; an agent that rediscovers the build command every session.
- **Why it's outdated:** agents, like new hires, are only as good as the context they can reach. Undocumented tribal knowledge is now a direct tax on every AI-assisted task.
- **Instead:** treat agent-readability as part of developer experience: checked-in instruction files (such as CLAUDE.md or AGENTS.md) with commands, conventions, and gotchas; scripted setup; architecture notes close to the code; packaged skills for repeated workflows; connections (for example via MCP) to the issue tracker, docs, and observability so the agent can look things up.
- **First step:** write down the five things a new engineer gets told in their first week and check them into the repo.

## Approve-every-step supervision

- **Looks like:** a person watching an agent and approving each command; or the opposite, an agent with broad production credentials and no limits.
- **Why it's outdated:** constant supervision caps the agent at human speed and trains people to click "yes" without reading. Unlimited access is the over-trust version.
- **Instead:** bound the blast radius, then grant autonomy inside it: sandboxes, scoped and short-lived credentials, permission policies that allow safe actions and require confirmation for irreversible ones, isolated branches or worktrees. Review the result, not each keystroke.
- **First step:** write an allowlist of read-only and locally reversible commands agents may run unprompted.

## One agent, one chat, one task at a time

- **Looks like:** all AI work is a person in an interactive session waiting for output.
- **Why it's outdated:** it leaves parallel and unattended work unused.
- **Instead:** several agents on independent tasks in separate worktrees; background and long-running tasks; agents triggered by events in CI (review on PR open, triage on test failure, scheduled dependency updates); specialized subagents for search, review, and verification.
- **First step:** move one recurring chore to an agent that runs on a schedule or a CI trigger and opens a PR.

## Process built on human-speed assumptions

- **Looks like:** "we don't have time to write tests / fix that tech debt / do the migration"; long debates over a design nobody has prototyped; two-week iterations for work that now takes an afternoon; tickets sized by typing effort.
- **Why it's outdated:** the cost of producing and changing code fell sharply. Trade-offs made when implementation was expensive (skip the tests, defer the refactor, argue instead of build) should be re-examined.
- **Instead:** prototype two or three options and compare them rather than debating; do the refactor and write the tests as a matter of course; shorten feedback cycles; spend the saved effort on what is still scarce, which is understanding the problem, judgment, and verification.

## Knowledge kept in individual heads

- **Looks like:** a few enthusiasts with private prompt collections and workflows; wide variation in results across the team.
- **Instead:** share what works as checked-in instructions, skills, plugins, and commands; review them like code; make enablement a team practice rather than an individual hobby.

## Premature headcount math

- **Looks like:** budgets or layoffs planned on an assumed productivity multiplier before any outcome has been measured.
- **Why it's a problem:** vendor-reported and self-reported gains have not translated uniformly into delivery outcomes, and the gain depends on the surrounding system. Planning on the assumption is planning on hope.
- **Instead:** baseline delivery and outcome metrics, measure the change, then decide. Gains more often show up first as cleared backlog and reduced toil than as fewer people needed.

## AI vanity metrics

"% of code written by AI", acceptance rate, tokens used, seats activated. See [metrics.md](metrics.md).
