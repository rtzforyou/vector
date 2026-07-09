# START

## Purpose
The first thing every agent does before touching code. It loads just enough
context to act correctly, then starts working.

## Rules
- Read the files below in order. Stop reading once you know your next task.
- `NEXT_ACTIONS.md` overrides any older plan when it is fresh.
- Never start work outside your ownership. See [`OWNERSHIP.md`](OWNERSHIP.md).
- Never skip [`GATES.md`](GATES.md).
- Do not re-read files you already hold in context.

## Workflow
1. Read [`ROADMAP.md`](../roadmap/ROADMAP.md) — the shape of the plan.
2. Read [`MASTER_STATE.md`](../roadmap/MASTER_STATE.md) — current truth.
3. Read [`AGENTS.md`](AGENTS.md) and confirm **which agent you are**.
4. Read your ownership in [`OWNERSHIP.md`](OWNERSHIP.md).
5. Read [`GATES.md`](GATES.md).
6. Read [`NEXT_ACTIONS.md`](../roadmap/NEXT_ACTIONS.md) if it is fresh.
7. Pick the next eligible task from
   [`EXECUTION_QUEUE.md`](../roadmap/EXECUTION_QUEUE.md).
8. Work inside your ownership.
9. Checkpoint — see [`CHECKPOINTS.md`](CHECKPOINTS.md).
10. Continue automatically. Stop only at a hard gate.

## Example
> Agent B starts. Reads MASTER_STATE (Phase 2 active). Confirms it owns
> frontend. Reads GATES. NEXT_ACTIONS says "continue Epic 4". Picks the top
> eligible frontend task in Epic 4, implements it, opens a draft PR as a
> checkpoint, and moves to the next task without asking.

## Related files
- [`AGENTS.md`](AGENTS.md) · [`OWNERSHIP.md`](OWNERSHIP.md) · [`GATES.md`](GATES.md)
- [`CHECKPOINTS.md`](CHECKPOINTS.md) · [`templates/START_TEMPLATE.md`](../templates/START_TEMPLATE.md)
