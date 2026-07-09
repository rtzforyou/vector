# Example — Two-Agent Project

A small product built by two AI agents: one backend, one frontend. Works for an
API + web app, an internal tool, or a simple SaaS.

## Agents
| Agent | Role | Owns | Forbidden |
|-------|------|------|-----------|
| Agent A | Backend / platform | `server/`, `api/`, data, migrations, secrets | `web/` |
| Agent B | Frontend | `web/`, UI, presentation | `server/`, migrations, secrets |

Shared files (`roadmap/`) are edited by whoever's task owns them; the other
proposes via PR. See [`../../core/OWNERSHIP.md`](../../core/OWNERSHIP.md).

## How they run in parallel
- A builds the endpoint; B builds the screen that calls it.
- They meet at a documented contract. See
  [`../../engine/FRONTEND_BACKEND_BOUNDARIES.md`](../../engine/FRONTEND_BACKEND_BOUNDARIES.md).
- Each opens draft PRs as checkpoints and continues.
- Both stop at the same hard gates (deploy, migration apply, auth changes).

## A day in the loop
```
A: START → takes "Session API" → draft PR #12 → takes "prepare migration #3"
   → GATE (apply) → STOPS, requests approval.
B: START → takes "Login form" (depends on Session API contract) → draft PR #13
   → takes "error states" → draft PR #14 → no more eligible → STOPS.
```

## Files to copy
- [`AGENTS.md`](AGENTS.md) — filled agent registry.
- [`NEXT_ACTIONS.md`](NEXT_ACTIONS.md) — a fresh instruction slice.
