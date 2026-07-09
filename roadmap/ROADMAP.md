# Roadmap

## Purpose
The overall plan. It lets an agent keep working without asking "what next?".

## Rules
- The roadmap is a hierarchy: **Phases → Epics → Tasks**. See
  [`PHASES.md`](PHASES.md), [`EPICS.md`](EPICS.md), [`TASKS.md`](TASKS.md).
- Current truth lives in [`MASTER_STATE.md`](MASTER_STATE.md).
- The freshest instruction lives in [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md) and
  overrides stale plans.
- What to pick right now comes from [`EXECUTION_QUEUE.md`](EXECUTION_QUEUE.md).
- Gates in the plan are marked; agents stop there. See
  [`GATES_IN_ROADMAP.md`](GATES_IN_ROADMAP.md).

## Workflow
1. Read this file for shape.
2. Read MASTER_STATE for where things stand.
3. Read NEXT_ACTIONS if fresh.
4. Take the top eligible item from the execution queue.
5. Work, checkpoint, continue. Stop only at gates.

## Example
```
Phase 1 — Foundation        [done]
Phase 2 — Core features     [active]
  Epic 2.1 — Accounts       [active]
  Epic 2.2 — Dashboard      [next]
Phase 3 — Polish            [planned]
```

## Related files
- [`MASTER_STATE.md`](MASTER_STATE.md) · [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md)
- [`templates/ROADMAP_TEMPLATE.md`](../templates/ROADMAP_TEMPLATE.md)
