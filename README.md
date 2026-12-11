# unSAFe

![You sure about that?](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExbzRnNmZ2aHJiaGp2MjdrcmRvcWV2a2xsZGczaTV3bnd0cW83NGt1MyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/bjB3gtFvREqqr5NAHW/giphy.gif)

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

In Claude Code, add this repository as a marketplace and install the plugin from it:

```
/plugin marketplace add apricotdotcool/unsafe-plugin
/plugin install unsafe@unsafe
```

To pick up later changes, run `/plugin marketplace update unsafe`.

From a local checkout instead:

```
/plugin marketplace add /path/to/unsafe-plugin
/plugin install unsafe@unsafe
```

Or try it for one session without installing, which requires no approval from anyone:

```
git clone https://github.com/apricotdotcool/unsafe-plugin.git
claude --plugin-dir ./unsafe-plugin
```

### claude.ai and the Claude desktop app

claude.ai and the desktop app take a skill as a ZIP upload rather than a plugin. Download [`unsafe.zip`](https://github.com/apricotdotcool/unsafe-plugin/releases/latest/download/unsafe.zip) from the latest release. Earlier versions are on the [releases page](https://github.com/apricotdotcool/unsafe-plugin/releases).

To build it yourself instead, zip from a clone with the `unsafe` folder at the top level of the archive:

```
git clone https://github.com/apricotdotcool/unsafe-plugin.git
cd unsafe-plugin/skills
zip -r ../../unsafe.zip unsafe
```

Skills need code execution, so first check that it is on: on an individual plan, in **Settings > Capabilities**, where it is called *Code execution and file creation* or *Create and edit files*. Then upload the ZIP:

- **claude.ai:** go to **Customize > Skills**, select **Add**, then **Upload skill**, and choose `unsafe.zip`.
- **Desktop app:** select **Customize** in the sidebar, then **Skills** (or **Plugins**, if that is what the sidebar shows), then **Add > Upload skill**. If the menu offers **Upload plugin** instead, use that.

The menu labels have moved between app versions, so follow what your screen says if it differs. On Team and Enterprise plans an admin has to allow skill uploads first, or can install the skill for everyone from **Organization settings > Plugins & skills**. An uploaded skill is personal to your account. The `/unsafe:unsafe` command is Claude Code only. Elsewhere, ask Claude to audit a process document and the skill picks it up from there.

## Test

The `evals/` suite checks that the skill fires on process, metrics, agile, AI-adoption, and regulated-deploy prompts, stays quiet on an unrelated coding prompt, keeps the voice dry without turning it on the user, and gives the advice it should. Each case runs three times with the plugin and three times without, and the report shows the difference:

```
claude plugin validate .
claude plugin eval . -j 6 --judge-model sonnet --no-publish
```

A full run starts 36 Claude sessions on your account. Add `--ablation none` to skip the no-plugin baseline, or `--case release-process` to run one case. Drop `--no-publish` to also publish the HTML report to claude.ai.

The graders are judged by Sonnet rather than the default Haiku. Some checks ask the judge to find one specific point in a long response, and Haiku sometimes misses it and reports a failure that is not there.

The plugin's own release gate is a command you can run, not a meeting you have to attend.

## Release

1. Bump `version` in `.claude-plugin/plugin.json` and merge to `main`. Claude Code users who installed from this repository see the new version as an update from here.
2. Tag that commit on `main` with the same version, and push the tag:

   ```
   git tag v1.1.0
   git push origin v1.1.0
   ```

The [build workflow](.github/workflows/build-skill-zip.yml) checks that the tag is on `main` and matches `plugin.json`, then publishes a `v1.1.0` release with the claude.ai / desktop ZIP attached. A tag with a suffix, such as `v1.1.0-rc.1`, becomes a prerelease and leaves the latest download alone. There is no release train; a release is whenever you push a tag.

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets this repo be added as a single-plugin marketplace
.github/workflows/
  build-skill-zip.yml  builds the claude.ai / desktop ZIP on version tags
skills/unsafe/
  SKILL.md             when to activate, how to respond, calibration, voice
  references/          the catalog, loaded on demand by topic
evals/
  <case>/prompt.md     the user message for the case
  <case>/graders/      what a good response does, one check per file
```

---

Not affiliated with or endorsed by Scaled Agile, Inc. SAFe is a registered trademark of Scaled Agile, Inc.
