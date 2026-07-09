# Master State

## Purpose
The single current-truth file. If two documents disagree about status, this one
wins (unless [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md) is fresher).

## Rules
- **One state file.** Everyone reads it at START; the owner keeps it current.
- Update it at every meaningful checkpoint. See
  [`core/CHECKPOINTS.md`](../core/CHECKPOINTS.md).
- Keep it short: current phase/epic, what's in progress, what's blocked, open
  gates.
- Record who owns each in-progress item. See [`core/OWNERSHIP.md`](../core/OWNERSHIP.md).
- Note any decision so it is not re-litigated.

## Workflow
1. Read at START.
2. Update after each checkpoint.
3. Record blockers and open gates explicitly.

## Example
```
Updated: <date>
Phase: 2 — Core features
Active epic: 2.1 Accounts
In progress:
  - Login form (Agent B) — draft PR #45
  - Session API (Agent A) — draft PR #44
Blocked:
  - Email verify — waiting migration apply (GATE)
Open gates: migration #003 apply
Decisions: use code `plan_pro` for pro checks (ADR-0003)
```

## Related files
- [`ROADMAP.md`](ROADMAP.md) · [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md)
- [`templates/MASTER_STATE_TEMPLATE.md`](../templates/MASTER_STATE_TEMPLATE.md)
