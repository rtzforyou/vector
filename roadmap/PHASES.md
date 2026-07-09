# Phases

## Purpose
A phase is a large stage of the roadmap. Phases give order to the work and a
sense of "done enough to move on".

## Rules
- Phases run mostly in sequence; the active phase is marked in
  [`MASTER_STATE.md`](MASTER_STATE.md).
- A phase groups **epics**. See [`EPICS.md`](EPICS.md).
- A phase has an entry condition and an exit condition.
- A phase can touch several **zones** (areas of the product).
- Don't start a later phase's work early unless it is explicitly eligible.

## Workflow
1. Define the phase goal and its exit condition.
2. List its epics and the zones they touch.
3. Mark the active phase in MASTER_STATE.
4. Move on when the exit condition is met.

## Example
```
Phase 2 — Core features
  Goal: users can sign up, log in, and see their dashboard.
  Zones: accounts, dashboard.
  Exit: signup + login + dashboard shipped and verified.
  Epics: 2.1 Accounts, 2.2 Dashboard.
```

## Related files
- [`ROADMAP.md`](ROADMAP.md) · [`EPICS.md`](EPICS.md)
