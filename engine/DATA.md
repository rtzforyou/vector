# Data

## Purpose
Rules for handling data and schema so changes stay safe and reversible.

## Rules
- **One source of truth** per fact. Don't duplicate the same data across stores.
- **Migrations are hard gates.** Never apply them autonomously. See
  [`core/GATES.md`](../core/GATES.md).
- **Migrations are forward-only in history.** Never edit an applied migration;
  add a new one.
- **Every migration has a rollback plan.**
- **Never mutate production data** without an explicit gate and a backup/plan.
- **Filter by owner/tenant explicitly** in multi-tenant queries — defense in
  depth, even if the datastore also enforces it.
- **Validate at the boundary**; don't rely on the client.

## Workflow
1. Write the schema change as a new migration file.
2. Include the rollback.
3. Open a draft PR with the migration (not applied) — checkpoint.
4. **Stop** at the apply gate; request approval.
5. After approval, apply and verify.

## Example
> Adding a column: the agent commits a new migration + rollback in a draft PR,
> then stops. It does not run the migration; applying is the human's gate.

## Related files
- [`SECURITY.md`](SECURITY.md) · [`core/GATES.md`](../core/GATES.md)
