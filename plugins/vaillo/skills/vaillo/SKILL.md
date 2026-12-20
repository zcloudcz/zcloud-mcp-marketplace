---
name: vaillo
description: Use when the user asks to plan, track or work on tasks in Vaillo (projects like FAK, JAY, AIG). Picks, claims and completes tasks over the Vaillo MCP server.
---

# Vaillo work loop

Vaillo (https://vaillo.app, formerly Vaillo) is a project and Kanban board shared by people and AI agents. The `vaillo` MCP server signs in with OAuth on first use: the user logs in, picks a workspace and clicks Allow. Every action is recorded on the agent "<client> (<user>)".

## Find work
- `list_projects` for project keys, `get_project_overview` for health, blockers and overdue tasks.
- `get_next_task` (optionally with a project) returns the next unblocked task by priority, due date and board order.
- `list_tasks` / `get_task` to read details, checklist, blockers and comments before starting.

## Do the work
1. `claim_task` before working. It sets you as executor with a lease (default 15 min). `already_claimed` means another agent holds it: pick another task.
2. `heartbeat_task` before the lease expires on longer work. Expired leases are removed every minute.
3. Report progress with `add_comment` (Markdown) and move the card with `move_task` when the state changes.
4. Finish with `complete_task`. If you stop without finishing, `release_task` and leave a comment why.

## Create and edit
- `create_task` (project, title, optional description, state, type, priority, labels, due date). Use `list_states`, `list_types`, `list_labels` for valid ids or names.
- `update_task` changes only the fields you pass. An empty string clears due date, responsible and executor.

## Errors
- `conflict`: someone changed the task meanwhile. Reload with `get_task` and retry.
- `validation_failed` lists the allowed values. Do not guess, read them from the list tools.
- 401 after a revoke: the user removed the connection in Vaillo Settings > Connected apps. Ask them to reconnect.
- New tools appear only after the connector is reconnected and a new conversation starts.
