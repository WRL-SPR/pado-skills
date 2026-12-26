<p align="center"><img src="assets/banner.svg" alt="pado-skills: agent skills for teams that work in Korean" width="100%"></p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a></p>

Coding agents can already write Korean. What drifts is the format: tone changes mid-screen, review comments have no severity, "done" reports don't say what was never run. These six small skills fix that. I made them because it bugged me.

## Install

**Claude Code**

```
/plugin marketplace add WRL-SPR/pado-skills
/plugin install korean@pado-skills
```

**Pado:** Agent connections → Browse → add `WRL-SPR/pado-skills` as a source. Pado checks a skill's files before installing it.

## Korean skills

Skills load on their own when a request matches. The skill text is written in Korean.

| Skill | Say | You get |
|---|---|---|
| [korean-code-review](plugins/korean/skills/korean-code-review/SKILL.md) | "코드 리뷰해 줘" | Severity labels, failure scenarios, a merge verdict |
| [korean-commit-pr](plugins/korean/skills/korean-commit-pr/SKILL.md) | "커밋해 줘" | Messages that follow the repository's existing format |
| [korean-work-report](plugins/korean/skills/korean-work-report/SKILL.md) | "뭐 했는지 정리해 줘" | What changed, what was verified, what was not |
| [korean-release-notes](plugins/korean/skills/korean-release-notes/SKILL.md) | "릴리스 노트 써 줘" | Changes described the way users feel them |
| [korean-ux-writing](plugins/korean/skills/korean-ux-writing/SKILL.md) | "문구 다듬어 줘" | One consistent tone, errors that say what to do next |
| [korean-privacy-check](plugins/korean/skills/korean-privacy-check/SKILL.md) | "개인정보 점검해 줘" | Checklist for Korean personal data, with legal article numbers (not legal advice) |

## Recommended from others

Not my work. They install from their own repositories, pinned to a reviewed version.

| Plugin | What it does | Before you install |
|---|---|---|
| [ponytail](https://github.com/DietrichGebert/ponytail) v5.4.0 | Smallest change that works, over-engineering review | In Claude Code it **installs hooks that run code**, is active in every session, and keeps a task log in `~/.config/ponytail/`. Turn off with `/ponytail off`. |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | Whole-repository security audit | A full audit can take hours and cost tens of dollars. Its README recommends running in a container. |

## Does it help?

Honest answer from a small test: a model finds about the same bugs with or without these skills. The difference is consistency: tone, labels, structure, and saying what wasn't checked. Tasks and notes are in [evals](evals/README.md).

## Add a skill

Create `plugins/korean/skills/<name>/SKILL.md` with `name` and `description` at the top, add the path to `.claude-plugin/marketplace.json`, and add a test task to `evals/`. Skills here contain text only: no scripts, no download commands.

## License

The Korean skills are [MIT](LICENSE). Recommended plugins follow their own licenses (both MIT).
