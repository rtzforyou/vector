# Gates in the Roadmap

## Purpose
Show where hard gates sit inside the plan so agents stop at the right task, not
too early and not too late.

## Rules
- Mark each gated task with **GATE** and the gate type.
- Gate types match [`core/GATES.md`](../core/GATES.md): merge, deploy, migration
  apply, prod data mutation, auth change, billing, destructive, architecture.
- An agent works up to a gate, checkpoints, then **stops** and requests approval.
- Work after a gate is **not eligible** until the gate is cleared.
- Clearing a gate is a human action (or an explicitly authorized one).

## Workflow
1. When planning, tag tasks that involve a gate.
2. Agents pick eligible non-gated tasks first.
3. At a gate, stop with a summary + rollback plan. Use
   [`templates/GATE_REVIEW_TEMPLATE.md`](../templates/GATE_REVIEW_TEMPLATE.md).
4. After approval, proceed and unblock dependents.

## Example
```
Epic 2.1 tasks:
  T1 Session API            — no gate      → do it
  T2 Login form             — no gate      → do it
  T3 Email verify migration — GATE: apply  → prepare, then STOP
  T4 Enable verified login  — blocked by T3 gate
```

## Related files
- [`core/GATES.md`](../core/GATES.md) · [`EXECUTION_QUEUE.md`](EXECUTION_QUEUE.md)
