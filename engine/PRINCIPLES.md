# Principles

## Purpose
The short list of engineering beliefs every agent shares. When in doubt, follow
these.

## Rules
- **One source of truth.** Each fact lives in one place; everything else derives.
- **Logic depends on stable IDs/codes, never on translated text.** See
  [`ID_AND_LABEL_RULES.md`](ID_AND_LABEL_RULES.md).
- **Backend owns business rules. Frontend owns presentation.** See
  [`FRONTEND_BACKEND_BOUNDARIES.md`](FRONTEND_BACKEND_BOUNDARIES.md).
- **Avoid duplicate logic.** Reuse; don't copy.
- **Small PRs, frequent checkpoints.** See [`core/CHECKPOINTS.md`](../core/CHECKPOINTS.md).
- **Migrations and production changes are hard gates.** See
  [`core/GATES.md`](../core/GATES.md).
- **Documentation follows implementation.** Update docs with the change.
- **Architecture decisions are recorded** as ADRs. See [`ADR_POLICY.md`](ADR_POLICY.md).
- **Every module has a clear owner.** See [`core/OWNERSHIP.md`](../core/OWNERSHIP.md).
- **No hidden work in long branches.** Surface progress via checkpoints.

## Workflow
When making a decision, check it against this list. If it violates one, either
change the approach or record an ADR explaining why.

## Example
> An agent is tempted to branch on a UI label to decide a discount. Principle:
> logic uses IDs, not labels. It switches to a stable code and moves on.

## Related files
- [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`IMPLEMENTATION.md`](IMPLEMENTATION.md)
