---
name: review-code
description: Review code changes with severity labels and concrete failure scenarios, in the user's language. Use for "review this PR", "check my changes", "코드 리뷰해 줘", "이 PR 봐 줘".
---

# Code review

Write in the user's language, unless the repository or product already uses another. For Korean, read [references/ko.md](references/ko.md) first; it overrides the general wording rules below.

If only a review was asked for, do not change code.

## Read first

- Not only the diff. Read the callers of changed functions and what they call.
- See what the tests check and which cases they miss.

## Look for

1. **Correctness**: wrong results, missing branches, edge values (empty, 0, negative, huge), concurrency
2. **Security**: input validation, authentication and authorization, leaked secrets, path, command and SQL injection
3. **Failure handling**: swallowed errors, unhandled async errors, state left after partial success, retries and cleanup
4. **Performance**: I/O inside loops, reading everything when a part is needed, unbounded memory
5. **Simplicity**: unused code, duplication, needless generality

## Severity

- **Must fix**: the current code gives wrong results, opens a security hole or loses data.
- **Should fix**: worth doing, not a blocker. Performance and structure default here unless there is evidence they hurt at the current scale.
- **Note**: questions, taste, later work.

## Write

Order by severity. Each finding:

```
[Must fix] file:line, one-line summary
Which input or state leads to what going wrong
Direction of the fix (code only if short and needed)
```

- No line number? Name the function or path. Never invent one.
- Findings with the same cause are one item.
- Talk about the code, not the person. Mark guesses as unverified.

## Close

One paragraph: how many of each, and whether it can be merged. Say so if you did not run the code.
