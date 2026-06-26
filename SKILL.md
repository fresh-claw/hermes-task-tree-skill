---
name: task-tree
description: Hermes task tree management and cross-session continuity. Stores the full tree in persistent_config.json and keeps a compact memory summary for recovery.
---

# Task Tree

Use this skill when the user asks to manage, list, resume, recover, or update a task tree in Hermes, WorkBuddy, OpenClaw, or a similar local Agent environment.

## Purpose

The task tree is an external working-memory system for long-running Agent work.

It keeps three levels clear:

1. Main task
2. Subtask
3. Concrete action

It also separates three user intents:

1. Record a task
2. Plan a task
3. Execute a task

## Storage

- Canonical file: `~/.hermes/config/persistent_config.json`
- Compact memory summary: Hermes memory entry named `TASK_TREE`
- Recovery source: `session_search`
- Optional mirror: Basic Memory, Obsidian, or another personal knowledge system

## Required Behavior

### Locate the Current Node

Before acting on any task-tree request:

1. Read the compact memory summary if available.
2. Read `~/.hermes/config/persistent_config.json`.
3. Identify the current node by task id, title, or recent active status.
4. If more than one node matches, ask a concise clarification question.

### List the Task Tree

When the user says "list task tree", "列出任务树", or similar:

1. Read `persistent_config.json`.
2. Print every task and subtask.
3. Put the id at the beginning of each line.
4. Put the status at the end of each line.
5. Preserve hierarchy with indentation.
6. Do not omit unfinished descendants.

Example:

```text
1 Personal website in_progress
    1.1 Design review completed
    1.2 Frontend build in_progress
        1.2.1 Home layout completed
        1.2.2 Login page in_progress
        1.2.3 Account page pending
    1.3 API integration pending
    1.4 Deploy pending
```

### Add a Task

When the user asks to add, record, or save a task:

1. Read the full JSON file.
2. Add the new node under the correct parent.
3. Assign the next numeric id.
4. Keep depth at three levels or less.
5. Write the merged JSON back.
6. Update the compact memory summary.
7. Confirm the update.
8. Do not execute the new task unless the user clearly asks to start.

### Update Status

Allowed statuses:

- `pending`
- `in_progress`
- `completed`
- `cancelled`

When a node changes:

1. Read the full JSON file.
2. Update the target node.
3. If every child is completed, mark the parent completed.
4. If any child is in progress, mark the parent in progress.
5. Write the merged JSON back.
6. Update the compact memory summary.

### Resume a Task

When the user says "continue", "resume", "继续", or references a task id:

1. Identify the node.
2. Use memory to get the compact state.
3. Use `session_search` for recent progress if needed.
4. State the node path first.
5. Continue from the recorded next step.

### Recover the Tree

When `persistent_config.json` is missing or invalid:

1. Read memory for the compact `TASK_TREE` entry.
2. Search history with `session_search`.
3. Rebuild the best available tree.
4. Ask the user to confirm uncertain nodes.
5. Write the recovered tree to `persistent_config.json`.
6. Update memory.

## Write Rule

Never replace the whole config from a partial object.

Always use this sequence:

1. Read the current JSON.
2. Parse it.
3. Merge the change.
4. Validate the full result.
5. Write the full result.

This protects other profile settings stored beside the task tree.

## Memory Summary Format

Keep the memory summary compact, ideally under 800 characters.

Example:

```text
TASK_TREE: full tree at ~/.hermes/config/persistent_config.json
1>site(design done/frontend>1.2.2 blocked/api todo/deploy todo)
2 todo rust
status: > in_progress, done completed, todo pending
```

Use the memory summary as an entry point. Use the JSON file for the full structure.

## JSON Shape

```json
{
  "task_tree": {
    "1": {
      "title": "Personal website",
      "status": "in_progress",
      "children": [
        {
          "id": "1.1",
          "title": "Design review",
          "status": "completed"
        }
      ]
    }
  }
}
```

## Validation

After creating or updating the config, validate it with:

```bash
python3 -m json.tool ~/.hermes/config/persistent_config.json > /dev/null
```

If validation fails, repair the JSON before continuing.

## User Intent Guard

Interpret these as record/update requests:

- "列出来"
- "记下来"
- "加入任务树"
- "保存到任务树"
- "mark as"
- "update status"

Interpret these as execution requests:

- "开始"
- "继续"
- "做"
- "run"
- "start"
- "continue"

If the wording is unclear, ask before acting.
