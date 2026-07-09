# Tasks

## Purpose
A task is the smallest unit of tracked work. Good tasks are small, clear, and
owned.

## Rules
- A task is **small** — ideally one PR. If it needs "and", split it.
- A task has: **ID**, **title**, **owner**, **status**, **dependencies**, **gate?**
- Status is one of: `todo`, `in_progress`, `blocked`, `done`.
- A task is **eligible** when it is in the owner's area, not blocked, and not
  behind an unmet gate.
- Update status at checkpoints. See [`core/CHECKPOINTS.md`](../core/CHECKPOINTS.md).

## Workflow
1. Write the task in the standard format.
2. Set owner, dependencies, and gate flag.
3. Move `todo → in_progress` when you start.
4. Checkpoint; move to `done` when verified.

## Example
```
T2 — Login form
  Owner: Agent B
  Status: in_progress
  Depends on: T1 (Session API)
  Gate: none
  Done when: form calls session API; loading/error/empty handled; tested.
```

## Related files
- [`EPICS.md`](EPICS.md) · [`EXECUTION_QUEUE.md`](EXECUTION_QUEUE.md)
- [`templates/TASK_TEMPLATE.md`](../templates/TASK_TEMPLATE.md)
