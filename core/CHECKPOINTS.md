# Checkpoints

## Purpose
A checkpoint is a safe save point that lets an agent keep working. It is **not**
a reason to stop. This is the rule that keeps autonomous work flowing.

## Rules
- These are checkpoints, and the agent **continues** after each:
  - a **draft PR**
  - a **report**
  - a **MASTER_STATE update**
  - a finished **task / sprint / epic**
- Checkpoint often. Small, frequent save points beat one big drop.
- A checkpoint must leave the repo in a consistent state (builds, no half-edits
  committed as done).
- Only a **hard gate** stops an agent. See [`GATES.md`](GATES.md).

## Workflow
1. Finish a unit of work.
2. Make a checkpoint (draft PR and/or report and/or state update).
3. Update [`MASTER_STATE.md`](../roadmap/MASTER_STATE.md) if the truth changed.
4. Pick the next eligible task and continue.
5. Stop only if the next step is a hard gate.

## Example
> Agent completes 3 tasks in an epic. After each: draft PR + one-line state
> update. After the third, the next task needs a deploy → it stops there. Three
> checkpoints, zero premature stops.

## Related files
- [`GATES.md`](GATES.md) · [`REPORTING.md`](REPORTING.md) · [`PR_POLICY.md`](PR_POLICY.md)
