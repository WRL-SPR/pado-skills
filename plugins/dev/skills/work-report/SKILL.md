---
name: work-report
description: Report finished work so a person can check it quickly, with what was verified and what was not. Use at the end of a coding task, or for "summarize what you did", "handoff note", "작업 보고해 줘", "뭐 했는지 정리해 줘".
---

# Work report

Write in the user's language, unless the repository or product already uses another. For Korean, read [references/ko.md](references/ko.md) first; it overrides the general wording rules below.

## Order

Leave out what does not apply.

1. **Outcome** first: done, partly done or blocked, in one sentence.
2. **Changed**: by file or feature, briefly.
3. **Verified**: commands run or screens seen, with results.
4. **Not verified**: tests not run, assumptions, remaining risk.
5. **Your decision**: options and one recommendation.
6. **Undo**: only if data or settings changed.

## Rules

- Nothing you did not run is "checked". A failure is reported as a failure.
- Reasons for a recommendation also come only from what you checked. Being told code is unused is not the same as having searched for it.
- State separately anything changed outside the request.
- No blow-by-blow history. Three to five lines are enough for a small task.
- If another format is required (for example a `Result:` last line), keep that format.
