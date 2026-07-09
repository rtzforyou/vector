# Epics

## Purpose
An epic is a group of related tasks with one clear goal. It's the unit teams plan
around.

## Rules
- One epic = one goal, achievable in a bounded set of tasks.
- An epic lists its **tasks**, **owner(s)**, **dependencies**, and **gates**.
- Tasks within an epic should be small. See [`TASKS.md`](TASKS.md).
- Mark dependencies so agents don't start blocked work.
- Mark gates so agents stop at the right place. See
  [`GATES_IN_ROADMAP.md`](GATES_IN_ROADMAP.md).

## Workflow
1. State the epic goal in one line.
2. Break it into small tasks.
3. Assign owners and note dependencies.
4. Flag any gate inside the epic.
5. Track progress in [`MASTER_STATE.md`](MASTER_STATE.md).

## Example
```
Epic 2.1 — Accounts
  Goal: users can sign up and log in.
  Owner: Agent A (backend), Agent B (frontend).
  Tasks:
    T1 Session API            (A) — no gate
    T2 Login form             (B) — depends on T1
    T3 Email verify migration (A) — GATE: apply
  Dependencies: T2 needs T1.
```

## Related files
- [`PHASES.md`](PHASES.md) · [`TASKS.md`](TASKS.md)
- [`templates/EPIC_TEMPLATE.md`](../templates/EPIC_TEMPLATE.md)
