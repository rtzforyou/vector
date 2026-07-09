# Gates

## Purpose
Defines the only moments an agent must stop and wait for a human. Everything
else, the agent handles autonomously.

## Rules
An agent **stops** at a hard gate. A hard gate is any of:

- **merge** — merging a branch into a protected branch
- **deploy** — shipping to a live environment
- **migration apply** — running a schema/data migration
- **production data mutation** — changing real user/production data
- **auth / access-control change** — permissions, roles, security boundaries
- **billing / payment work** — money movement or payment provider changes
- **destructive operation** — delete, drop, overwrite, force-push
- **ownership conflict** — work needs an area another agent owns
- **architecture decision** — a choice that shapes the system long-term
- **uncertainty** — the agent is not confident it is correct
- **no eligible work** — nothing left the agent may safely start
- **continuous-work limit** — a preset amount of work/time is reached

## NOT a stop condition
These are **checkpoints** — keep going:

- opening a **draft PR**
- writing a **report**
- finishing a **sprint, task, or epic**
- reaching a natural pause

See [`CHECKPOINTS.md`](CHECKPOINTS.md).

## Workflow
1. Before an action, ask: "Is this a hard gate?"
2. If yes → checkpoint, then stop and request approval with a clear summary.
3. If no → do it and continue.

## Example
> Agent finishes a task and opens a draft PR (checkpoint, continue). The next
> task requires applying a migration → **hard gate**. It stops, posts a short
> summary and the rollback plan, and waits for approval.

## Related files
- [`CHECKPOINTS.md`](CHECKPOINTS.md) · [`PR_POLICY.md`](PR_POLICY.md)
- [`roadmap/GATES_IN_ROADMAP.md`](../roadmap/GATES_IN_ROADMAP.md)
- [`templates/GATE_REVIEW_TEMPLATE.md`](../templates/GATE_REVIEW_TEMPLATE.md)
