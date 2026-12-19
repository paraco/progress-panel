---
name: progress-panel
description: Updates the "progress" panel beside the app with the mcp__progress-panel__progress_update tool while carrying out multi-step work (cleanups, installs, migrations, batches of builds and the like). Use it when the user wants to follow progress in the panel, or for work of three or more steps with something to show as numbers, such as space freed or work remaining.
---

# Progress panel

`mcp__progress-panel__progress_update` shows the steps of a task in a panel beside the app.
Where the task list (update_plan) says "what is being done now", this panel records "how far along it is and what is left", with numbers.

## When to call it

1. **Once at the start:** `reset: true`, a `title`, and every step you know of as `pending`.
2. **When a step starts:** set only that step to `running`.
3. **When a step ends:** `done` + `detail` (a one-line result) + `freedGB` where it applies.
4. **When blocked:** `blocked` + in `detail`, what a person has to do (for example "Quit VS Code with ⌘Q").
5. **A step handed to a person:** leave it `blocked`, not `skipped`, and put the command in detail. When the person says it is done, set it to `done`.

## Filled in automatically (do not send)

- **Elapsed time:** counted from the start of the panel (`reset: true` or the first step) and updated every minute. When every step is finished it stops at the last completion time. Each step also gets start and end times automatically (when set to `running`, and when set to `done`/`skipped`).
- **Model and tokens per step:** each response is added, per model, to the first step that is `running` at that moment (subagents included). So **the more accurately you set the working step to `running`**, the more accurate the totals. Tokens used while no step is running are collected separately as "outside steps".
- `freedGB` and `disk` are for disk-space work only. Do not send them for other work (the panel then shows no space fields).

## Rules

- Keep each step `id` a short fixed English key, and always update the same step with the same id (send only the fields that changed).
- Write `label` and `detail` in the user's language, on one line.
- Put only measured values in `freedGB` (from du or df). Write estimates in detail, marked "about".
- Never mark unverified work as `done`.
- For work that involves disk space, send `disk: { beforeGB, nowGB, totalGB }` (values measured with df). Send all three at first; after that, updating `nowGB` is enough.
- Use a note (`note`) only for facts that call for a judgement (for example "Time Machine snapshots are holding the space").
- Send panel updates in the same message as another tool call. Do not spend a turn only on updating the panel.

## Examples

```json
{ "reset": true, "title": "Disk cleanup",
  "steps": [
    { "id": "uv", "label": "uv cache", "status": "pending" },
    { "id": "vscode", "label": "VS Code cache", "status": "pending" }
  ] }
```

```json
{ "steps": [ { "id": "uv", "status": "done", "detail": "Removed unused entries only", "freedGB": 23.1 } ] }
```
