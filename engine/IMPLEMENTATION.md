# Implementation

## Purpose
How to write a change so it is small, safe, and easy to review.

## Rules
- **One change per PR.** If you describe it with "and", split it.
- **Match the surrounding code.** Naming, style, and patterns.
- **Read before you edit.** Understand the file you change.
- **No dead code, no commented-out blocks** left behind.
- **Verify before marking ready.** Build and test locally.
- **Docs with the change**, in the same PR.
- **Never leave a silent failure.** Handle and surface errors.
- **Stop at hard gates** (deploy, migration, prod data). See
  [`core/GATES.md`](../core/GATES.md).

## Workflow
1. Read the relevant files.
2. Make the smallest change that solves the task.
3. Add/adjust tests. See [`TESTING.md`](TESTING.md).
4. Update docs.
5. Open a draft PR (checkpoint) → continue.
6. Mark ready when verified; stop for merge (gate).

## Example
> Task: add a field. The agent reads the model, adds the field + migration file
> (not applied — gate), exposes it, updates the doc, and opens a draft PR. It
> stops before applying the migration.

## Related files
- [`PRINCIPLES.md`](PRINCIPLES.md) · [`TESTING.md`](TESTING.md)
- [`core/PR_POLICY.md`](../core/PR_POLICY.md)
