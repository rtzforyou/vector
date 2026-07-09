# PR Policy

## Purpose
How agents use pull requests. In Vector, a **draft PR is a checkpoint**; merging
is a **hard gate**.

## Rules
- Keep PRs **small** and focused on one change.
- Open PRs as **draft** while working — this is a checkpoint, not a merge request.
- Mark ready for review only when the change is complete and verified.
- **Never merge autonomously.** Merge is a hard gate. See [`GATES.md`](GATES.md).
- Every PR body says: what, why, how to verify, risk, rollback.
- Use the checklist in
  [`templates/PR_CHECKLIST_TEMPLATE.md`](../templates/PR_CHECKLIST_TEMPLATE.md).
- Stay inside your ownership. Cross-area changes need an exception
  ([`EXCEPTIONS.md`](EXCEPTIONS.md)).

## Workflow
1. Branch from the current base.
2. Make a small change.
3. Open a **draft PR** (checkpoint) → continue.
4. When complete and verified → mark ready.
5. **Stop** and request merge approval (hard gate).

## Example
> Three draft PRs open across an epic, each a checkpoint. When the epic is done
> and green, the agent marks them ready and stops for merge approval.

## Related files
- [`GATES.md`](GATES.md) · [`CHECKPOINTS.md`](CHECKPOINTS.md)
- [`engine/IMPLEMENTATION.md`](../engine/IMPLEMENTATION.md)
