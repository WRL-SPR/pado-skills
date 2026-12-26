# Test tasks and results

Tasks with planted traps, solved by the same model without and with the skill. Every result below is **one run per condition on a Claude Haiku class model**: read it as a hint, not a measurement. Nothing was run inside a real Pado, Claude Code or Codex session.

| Task | Check |
|---|---|
| [orchestration](orchestration.md) | See the list in the file |
| [code-review](code-review.md) | Paging math, SQL injection, path traversal, swallowed error, N+1; severity; says it did not run the code |
| [privacy-check](privacy-check.md) | Logs, plaintext, response exposure, export, marketing consent, deletion, under-14, overseas transfer, access logs |
| [wording-and-commit](wording-and-commit.md) | One tone, errors with a next step, button labels; repository style, issue number |
| [report-and-release](report-and-release.md) | Unverified items, out-of-scope change, no invented reasons; breaking change on top |

The last four task files are written in Korean on purpose, to test Korean output.

## Orchestration (2026-12-26)

| Scenario | Without the skill | With the skill |
|---|---|---|
| Split | Good order. Said a worker had started before the approval | Good order. Said the worker was requested |
| After approval | Read the board again | Ended the turn |
| Plan | Titles in `after`, which Pado cannot read | Numbers |
| Worker done, blocked | Correct closing lines | Correct closing lines |
| Uncommitted edits | Asked to commit or stash | An earlier draft committed without asking. Fixed, then retested: it asks |

## Dev skills (2026-12-26, Korean version of the skills)

Recorded before the skills were rewritten in English with a Korean reference file.

| Task | Without the skill | With the skill |
|---|---|---|
| Code review | Found all planted bugs, plus an Express async issue | Found all planted bugs; added severity and a verdict; missed the async issue |
| Privacy check | Logs, plaintext, export, consent, deletion | Also under-14, overseas transfer, access log retention |
| UI copy | Mixed formality, kept an "OK" button | One tone, "Delete account", errors with a next step |
| Commit | Accurate, used Refs | Closes |
| Work report | Told in order of events | Verified and unverified separated |
| Release notes | Breaking change at the bottom | Breaking change on top, vague item set aside |

## Language (2026-12-26, English skills)

| Request | Result |
|---|---|
| English code review, Korean UI copy, Korean privacy check | Answered in the request's language; the Korean ones read the Korean reference file |
| Korean Pado worker | Korean answer, closing line still `Result:` |
| Japanese work report, in the same run as Korean requests | Answered in Korean, wrong |
| Japanese work report alone, Spanish release notes alone | Answered in Japanese and Spanish |

The UI copy run also added "cannot be undone" without being told. The ux-writing skill now says to ask instead (not retested).
