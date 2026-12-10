# UNSAFE

(╯°□°)╯︵ ┻━┻

A Claude Code plugin that notices when you are about to formalize a practice the industry quietly retired, says so, and tells you what replaced it.

Most outdated engineering practices began as reasonable answers to real constraints. Deploys were rare and manual, tests were slow or absent, and only humans could write code. The constraints left. The meetings stayed. unSAFe defends the objective (manage change risk, satisfy the auditor, know whether engineering is working) and replaces the mechanism (a weekly meeting, a ticket count, a folder of screenshots).

When a conversation touches the software development lifecycle, engineering productivity, DevOps, release management, agile process, governance, or AI adoption, the `unsafe` skill activates and Claude will:

- flag practices the industry has moved past, briefly and once, then get back to what you asked for,
- describe what the practice has become, accurately enough that the description does most of the arguing,
- recommend the modern alternative and a first step sized to your authority, since an individual engineer cannot abolish the CAB but can get config changes pre-approved,
- when asked to build the outdated thing (a CAB charter, a per-developer productivity dashboard), give that guidance first and ask whether you still want it before doing the work, then do whatever you choose without bringing it up again,
- note where the old practice is still legitimate: regulated, safety-critical, firmware, app-store, and similar contexts where the constraint never left.

The recommendations are aimed at the practice and never at the people, who mostly inherited it. Anything Claude drafts for you to use, such as the policy, the checklist, or the dashboard spec, is written straight. The jokes stay in the commentary, where they cannot end up in front of the process owner by accident.

For example:

> **Outdated: change advisory board.** A weekly meeting in which the people furthest from the code decide whether it is safe, on the strength of a form. Its main output is delay, which makes each release bigger, which makes the next meeting feel even more necessary. *Accelerate* measured this: external approval slowed delivery and did nothing for failure rates, which is worse than having no approval process at all. **Instead:** let the person who read the diff approve it, and let the pipeline say no. **First step:** get config changes pre-approved as standard changes, then watch nothing bad happen.

Invoke it directly to audit a process document, release checklist, pipeline config, or metrics plan:

```
/unsafe:unsafe docs/release-process.md
```

You get a verdict, a findings table ordered by what is costing you the most lead time, a sincere list of what is already good, and the one or two changes that unlock the rest.

## What it covers

| Area | Examples |
|---|---|
| Change and release | Change advisory boards, change windows and freezes, manual testing phases, release trains, long-lived branches, hardening sprints, manual deploys |
| Metrics | Lines of code, PR and ticket counts, velocity as performance, utilization targets, individual scorecards, coverage targets, AI vanity metrics |
| Agile in name only | Water-Scrum-fall, fixed scope/date/budget, PI planning, feature factories, estimation theater, ceremony cargo cults |
| AI in engineering | Agents used only as autocomplete, blanket bans, unverified AI output, review bottlenecks, context starvation |
| Governance | Segregation of duties by org chart, screenshot audits, security as a final gate, architecture review boards, tool approval committees |
| Operations and teams | Dev/ops wall, the "DevOps team" silo, ticket-ops, blame postmortems, threshold alerting, project teams, microservices by default |

New is not automatically better either. Microservices by default, "% of code written by AI", and DORA metrics turned into a team leaderboard get flagged with the same enthusiasm as the CAB.

The catalog lives in [`skills/unsafe/references/`](skills/unsafe/references/). It is written straight, as source material: each entry lists what the practice looks like, why it is outdated, what to do instead, when it is still legitimate, and a first step. Claims cite DORA, *Accelerate*, SPACE, DevEx, and *Team Topologies* rather than the statistics everyone repeats and nobody can source.

## Install

From a local checkout:

```
/plugin marketplace add /path/to/unsafe-plugin
/plugin install unsafe@unsafe
```

Or try it for one session without installing, which requires no approval from anyone:

```
claude --plugin-dir /path/to/unsafe-plugin
```

## Test

The `evals/` suite checks that the skill fires on process, metrics, agile, AI-adoption, and regulated-deploy prompts, stays quiet on an unrelated coding prompt, keeps the voice dry without turning it on the user, and gives the advice it should. Each case runs three times with the plugin and three times without, and the report shows the difference:

```
claude plugin validate .
claude plugin eval . -j 6 --judge-model sonnet --no-publish
```

A full run starts 36 Claude sessions on your account. Add `--ablation none` to skip the no-plugin baseline, or `--case release-process` to run one case. Drop `--no-publish` to also publish the HTML report to claude.ai.

The graders are judged by Sonnet rather than the default Haiku. Some checks ask the judge to find one specific point in a long response, and Haiku sometimes misses it and reports a failure that is not there.

The plugin's own release gate is a command you can run, not a meeting you have to attend.

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets this repo be added as a single-plugin marketplace
skills/unsafe/
  SKILL.md             when to activate, how to respond, calibration, voice
  references/          the catalog, loaded on demand by topic
evals/
  <case>/prompt.md     the user message for the case
  <case>/graders/      what a good response does, one check per file
```

---

Not affiliated with or endorsed by Scaled Agile, Inc. SAFe is a registered trademark of Scaled Agile, Inc.
