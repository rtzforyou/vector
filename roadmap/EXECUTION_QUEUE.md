# Execution Queue

## Purpose
The ordered list of what to pick next. It turns the roadmap into a simple "take
the top eligible item" loop.

## Rules
- The queue is ordered by priority.
- An agent takes the **top item that is eligible for its role**: in its
  ownership, not blocked, not behind an unmet gate.
- Skip items owned by other agents or blocked by gates/dependencies.
- When the queue is empty for your role → that is the **no eligible work** gate;
  stop. See [`core/GATES.md`](../core/GATES.md).
- Keep the queue in sync with [`MASTER_STATE.md`](MASTER_STATE.md) and
  [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md).

## Workflow
1. Read the queue at START.
2. Scan top-down for the first item eligible for you.
3. Take it, work, checkpoint, continue.
4. Repeat until only gated/blocked items remain → stop.

## Example
```
Priority order (role in brackets):
  1. Session API            [A]  eligible → A takes it
  2. Login form             [B]  eligible → B takes it
  3. Email verify migration [A]  GATE: apply → prepare then stop
  4. Dashboard widgets      [B]  depends on 2 → not yet
```
Agent A does #1, reaches #3's gate, stops. Agent B does #2, then waits on #4.

## Related files
- [`MASTER_STATE.md`](MASTER_STATE.md) · [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md)
- [`GATES_IN_ROADMAP.md`](GATES_IN_ROADMAP.md)
