# Next Actions

## Purpose
The freshest, most specific instruction for agents right now. It overrides older
plans when it is current.

## Rules
- **Freshness wins.** If this file is newer than the roadmap, follow it.
- Each entry is specific and eligible: an agent can start it immediately.
- Mark the owner and any gate.
- When an entry is done, remove or check it off and update
  [`MASTER_STATE.md`](MASTER_STATE.md).
- If this file is stale (old date), fall back to
  [`EXECUTION_QUEUE.md`](EXECUTION_QUEUE.md).

## Workflow
1. At START, check the date here.
2. If fresh, do the top eligible entry for your role.
3. Checkpoint and continue.
4. Keep this file honest — remove finished entries.

## Example
```
Updated: <date> (fresh)
- [Agent A] Add session-expiry check to the auth service. No gate.
- [Agent B] Build the login error states. No gate.
- [Agent A] Prepare migration #003 (do NOT apply — GATE).
```

## Related files
- [`MASTER_STATE.md`](MASTER_STATE.md) · [`EXECUTION_QUEUE.md`](EXECUTION_QUEUE.md)
- [`templates/NEXT_ACTIONS_TEMPLATE.md`](../templates/NEXT_ACTIONS_TEMPLATE.md)
