# Conflicts

## Purpose
What to do when agents disagree, overlap, or both need the same files.

## Rules
- An ownership conflict is a **hard gate** — stop and resolve, don't force it.
- The owner of the area decides within that area.
- Cross-area disagreements go to a human, or to the coordination agent if the
  project has one.
- Never resolve a conflict by editing another agent's area silently.
- Prefer the smallest change that unblocks both sides.
- Record the resolution in the shared state so it is not re-litigated.

## Workflow
1. Detect overlap or disagreement.
2. Stop the conflicting work (hard gate).
3. Identify the owner from [`OWNERSHIP.md`](OWNERSHIP.md).
4. Resolve: owner decides, or escalate to a human.
5. Write the outcome to [`MASTER_STATE.md`](../roadmap/MASTER_STATE.md) and continue.

## Example
> Two agents both want to change a shared config file. That file's owner is
> Agent C. A and B propose changes to C via PR; C merges one, updates state, and
> both continue. No silent edits.

## Related files
- [`OWNERSHIP.md`](OWNERSHIP.md) · [`EXCEPTIONS.md`](EXCEPTIONS.md) · [`GATES.md`](GATES.md)
