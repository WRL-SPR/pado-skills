---
name: commit-pr
description: Write git commit messages and pull request descriptions that follow the repository's existing style and language. Use for "commit this", "write the PR description", "커밋해 줘", "PR 본문 써 줘".
---

# Commit messages and PR descriptions

First read `git log -20` and `git diff --staged`. The repository's language and format (prefixes, issue references, tone) win over everything below. With no history, use the user's language. For a Korean message, read [references/ko.md](references/ko.md).

## Commit

- Subject: one line, about 50 characters, no trailing period, says what changed.
- Body after a blank line says **why**; the diff already says what. Wrap near 72 characters.
- Last line links the issue: `Closes #123` if it fully resolves it, `Refs #123` if not.
- If unrelated changes are mixed, suggest splitting them.

## PR description

In this order, leaving out what does not apply:

1. **Summary**: what changes, in a sentence or two
2. **Why**: the problem and the issue
3. **Changes**: where a reviewer should look
4. **How it was checked**: commands run and their results
5. **Watch out**: migration, config, rollback, what is still unverified

Never write that something was checked if it was not. If tests were not run, say so.
