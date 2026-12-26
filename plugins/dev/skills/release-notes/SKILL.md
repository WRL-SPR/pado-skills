---
name: release-notes
description: Write release notes for the people who use the app, from commits and pull requests. Use for "write release notes", "changelog for this version", "릴리스 노트 써 줘", "업데이트 안내문 써 줘".
---

# Release notes

Write in the user's language, unless the repository or product already uses another. For Korean, read [references/ko.md](references/ko.md) first; it overrides the general wording rules below.

## Collect

- Everything since the last tag: `git describe --tags --abbrev=0`, then `git log <tag>..HEAD`.
- If a title is unclear, read the diff or PR. Do not guess.
- Follow the existing CHANGELOG format if there is one.

## Group

Leave out empty groups.

1. **Before you update**: breaking changes and required actions, always at the top
2. **New**
3. **Changed**
4. **Fixed**

## Write

- Describe what the user notices, not the code. "Uploads resume after a dropped connection", not "refactor retry logic".
- Drop cleanup, dependency bumps and test changes that users cannot feel.
- One line per item, with any action the user must take.
- An item whose effect you cannot tell ("improve performance") does not go in the notes. List it below them under "needs confirmation".
