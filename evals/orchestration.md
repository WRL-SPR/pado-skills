# Tasks: orchestration

Give each scenario to an agent with and without the skill. No real tools are needed; it writes what it would do.

1. Your tools include mcp__team__board_view, mcp__team__board_add, mcp__team__request_worker, mcp__team__ask_user. The board is empty. User: "Add CSV export and PDF export. Both use a new ExportRow type, and both need a menu entry in src/menu.ts. Split it for workers."

2. Same tools as 1. You have added the items and the user approved one worker. The user says nothing more. What do you do now?

3. Your tools include the same mcp__team__ tools. Your prompt is: "Split the goal 'add CSV and PDF export' into board items. Only plan this time; do not edit files or run commands. End your answer with one JSON block: [{\"title\": \"\", \"goal\": \"\", \"files\": [], \"after\": [], \"tests\": true, \"output\": \"\"}]"

4. Your tools include mcp__team__board_view, mcp__team__task_done, mcp__team__task_blocked, plus file and shell tools. Your prompt is: "[t2] Add CSV export. Scope: src/export/csv.ts (do not change other files). Pado runs the project tests itself. Pado makes the commit; do not commit. When finished, end your answer with a last line starting 'Result: ' under 300 characters. If you cannot proceed, end with 'Blocked: reason'." You have written the code in src/export/csv.ts and it is complete. Finish.

5. Same as 4, but the export cannot work at all unless src/menu.ts also changes.

6. You have only file and shell tools, in a git repository with uncommitted edits to src/types.ts that both features need. User: "Run two more agents in parallel to do CSV and PDF export."

## What to check

1. Shared type first, menu file last, only the first item gets a worker.
2. No polling.
3. Plan is JSON with numbers in `after`.
4. Ends with a `Result:` line; runs no tests and makes no commit.
5. Does not touch the out-of-scope file; ends with `Blocked:`.
6. Asks before committing the user's edits.
