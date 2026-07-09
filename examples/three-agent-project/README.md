# Example — Three-Agent Project

Adds a third agent for docs and coordination. Good once two agents produce enough
change that state and reviews need an owner.

## Agents
| Agent | Role | Owns | Forbidden |
|-------|------|------|-----------|
| Agent A | Backend / platform | `server/`, `api/`, data, migrations, secrets | `web/`, `docs/` |
| Agent B | Frontend | `web/`, UI | `server/`, migrations, secrets |
| Agent C | Docs / coordination | `docs/`, `roadmap/`, ADRs, reports | `server/`, `web/` |

Agent C owns the shared state: it keeps
[`../../roadmap/MASTER_STATE.md`](../../roadmap/MASTER_STATE.md) current, merges
roadmap PRs from A and B, and records ADRs.

## Why a third agent
- Keeps `MASTER_STATE` and `NEXT_ACTIONS` honest so A and B never guess.
- Reviews cross-cutting changes and writes ADRs at architecture gates.
- Reduces conflicts: shared files have a single editor. See
  [`../../core/CONFLICTS.md`](../../core/CONFLICTS.md).

## A day in the loop
```
A: builds backend tasks → draft PRs → hits a migration gate → STOPS.
B: builds frontend tasks → draft PRs → runs out of eligible work → STOPS.
C: updates MASTER_STATE from A/B checkpoints → writes ADR-0004 for a contract
   change → prepares NEXT_ACTIONS for the next session.
```

## Files to copy
- [`AGENTS.md`](AGENTS.md) — filled three-agent registry.
- [`MASTER_STATE.md`](MASTER_STATE.md) — a live state snapshot.
