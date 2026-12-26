---
name: pado-orchestration
description: Split work across coding agents and finish items the way Pado judges them. Use for "split this work", "run agents in parallel", "작업 나눠서 해", "여러 에이전트로 해 줘", when the prompt is a Pado task asking for a Result or Blocked line, when Pado team tools (board_add, task_done) are attached, or before merging several agents' work.
---

# Pado orchestration

## Find your role

Take the first row that matches. Tool names may carry a prefix such as `mcp__team__`.

| Sign | Role |
|---|---|
| Your task asks you to end with `Result:` or `Blocked:`, or you have `task_done` | Worker |
| Your task asks for the plan as a JSON list | Planner |
| You have `board_add` | Lead |
| None of these | Without Pado |

Talk to the user, and write titles and goals, in their language. Keep `Result:`, `Blocked:`, JSON keys and tool names exactly as written here: Pado reads them, so a translated or reworded one can be missed.

Never describe a call you cannot make, or say a worker started when it did not.

## Worker

The task in your prompt is the contract. Nothing below overrides it.

- Edit only the files in its scope. If another file must change, do not edit it: end with `Blocked:` and name the file.
- If the task says Pado runs the tests, do not run them. If it says Pado commits, do not commit.
- **The last line of your final answer is always one of these**, even if you also called `task_done` or `task_blocked`:
  - `Result: <what changed and where>`, within the length the task gives
  - `Blocked: <reason>`
- Pado judges the item by that line. Without it the item waits for a person.
- Do not claim a test passed if you did not run it.
- `ask_user` takes one yes/no question. Use it only for a decision you cannot make.

## Splitting work (Planner, Lead, Without Pado)

- Default to one agent. Several cost many times the tokens. Split only if each part can be built and tested without another's unfinished work.
- List the files of every part (20 at most). Parts that can run at the same time never share a file.
- A new type or signature that several parts use: a small part of its own, **first**.
- A wiring file that every part must edit (menu, routes, lockfile, changelog): one part, **last**.
- Each goal must make sense to a worker who sees no other part.

## Planner

Do not edit files or run commands. Answer in the JSON shape the task gives, at most 12 parts; `after` holds the numbers (from 1) of earlier parts, never titles or ids: anything else breaks the whole plan. Do not also call `board_add`: the items would appear twice.

## Lead

1. `board_view`. It shows id, status, title, order and results, **not goals or files**. If an existing item might overlap yours, ask the user instead of guessing.
2. `board_add` per part: `title` (120 characters), `goal` (2000), `output` (300), `files`, `after`, `tests`. `after` takes ids that already exist, so add prerequisites first.
3. `request_worker` (`item`, `why`) only for an item with nothing unfinished in `after`. It waits for the user. A no is final.
4. **Do not poll.** There is no wait tool. Say what you added and end your turn; read results with `board_view` later.

Pado and the user decide when an item is done.

## Without Pado

Say that no Pado team tools are attached.

To run another agent, use your own subagent tool, or, with the user's approval for that vendor's tokens, Pado's headless CLI if `pado-cli --help` works (the Pado installer does not include it):

```
pado-cli run . --agent codex --prompt-file part.md --copy --json
```

It runs one turn in a separate work copy and merges nothing; `place` in the report is the copy. Exit code 3 means a person has to look.

Otherwise prepare one `git worktree` and one brief per part for the user to start.

- Copies and worktrees do not contain uncommitted edits. If the parts need them, **stop and ask** before committing: they are the user's edits. Do not commit, stash or create worktrees until the user answers.
- Never use the shared `git stash` or work in another agent's tree.
- Each part reports what it did, test results with numbers, and what is left.
- Merge one part at a time and run the full tests after each. With `pado-cli`: `check --json` on the diff, `review --agent <other vendor>` for a second opinion.
