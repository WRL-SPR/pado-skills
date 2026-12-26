<p align="center"><img src="assets/banner.svg" alt="pado-skills: multi-agent orchestration skills for Pado" width="100%"></p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a></p>

Skills for running several coding agents together in **Pado**, the IDE I'm building. An agent in a CLI such as Claude Code or Codex learns which role it has and how to hand work off without collisions. A set of everyday dev skills comes with it.

The skills are written in English and answer in your language.

## Pado orchestration

[pado-orchestration](plugins/pado/skills/pado-orchestration/SKILL.md) picks a role from what the session actually has:

| Role | When | What the agent does |
|---|---|---|
| Lead | Pado team tools with `board_add` | Splits work onto the board, asks you before adding a worker, does not poll |
| Planner | Pado asks for a plan | Answers with the JSON list only, edits nothing |
| Worker | A Pado task brief | Stays in its files and closes with `Result:` or `Blocked:` |
| Without Pado | No team tools | Separate work copies, one owner per file, merge one at a time |

**What it is not:** Pado is private for now, and the skill alone does not start agents. Team tools come from the Pado app, and `pado-cli` is built from Pado's source, not installed with it.

## Install

**Claude Code**

```
/plugin marketplace add jinquell/pado-skills
/plugin install pado@pado-skills
/plugin install dev@pado-skills
```

**Pado:** Agent connections → Browse → add `jinquell/pado-skills` as a source. Pado checks a skill's files before installing it.

## Dev skills

These came from small annoyances: tone that drifts, reviews with no severity, "done" reports that skip what was never run. They load on their own when a request matches. Language-specific rules live in a `references/` file that is read only when needed (Korean for now).

| Skill | Say | You get |
|---|---|---|
| [review-code](plugins/dev/skills/review-code/SKILL.md) | "Review this PR" | Severity labels, failure scenarios, a merge verdict |
| [commit-pr](plugins/dev/skills/commit-pr/SKILL.md) | "Commit this" | Messages that follow the repository's existing style |
| [work-report](plugins/dev/skills/work-report/SKILL.md) | "Summarize what you did" | What changed, what was verified, what was not |
| [release-notes](plugins/dev/skills/release-notes/SKILL.md) | "Write release notes" | Changes described the way users feel them |
| [ux-writing](plugins/dev/skills/ux-writing/SKILL.md) | "Polish this copy" | One tone, errors that say what to do next |
| [privacy-check](plugins/dev/skills/privacy-check/SKILL.md) | "Check our PII handling" | A checklist, with a Korean law reference (not legal advice) |

## Recommended from others

Not my work. They install from their own repositories, pinned to a fixed version.

| Plugin | What it does | Before you install |
|---|---|---|
| [ponytail](https://github.com/DietrichGebert/ponytail) v5.4.0 | Smallest change that works, over-engineering review | In Claude Code it **installs hooks that run code**, is active in every session, and keeps a task log in `~/.config/ponytail/`. Turn off with `/ponytail off`. |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | Whole-repository security audit | A full audit can take hours and cost tens of dollars. Its README recommends running in a container. |

## Does it help?

In small single-run tests on a light model, the differences were in form more than in insight. With the orchestration skill, plans used the dependency format Pado can read and a requested worker was not reported as started. For the dev skills, the same bugs tend to be found either way; tone, labels, structure and saying what wasn't checked improve. Tasks and results are in [evals](evals/README.md).

## Add a skill

Create `plugins/<plugin>/skills/<name>/SKILL.md` in English with `name` and `description` at the top, add the path to `.claude-plugin/marketplace.json`, and add a test task to `evals/`. Skills here contain text only: no scripts, no download commands.

## License

The Pado and dev skills are [MIT](LICENSE). Recommended plugins follow their own licenses (both MIT).
