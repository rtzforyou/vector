# Handoff

## Purpose
How one agent passes work or context to another without losing information.

## Rules
- A handoff must be **self-contained**: the receiver should not need the sender's
  chat history.
- Include: goal, current state, what's done, what's left, blockers, and links.
- Put shared changes behind a **PR or the shared state file**, not private notes.
- If the handoff crosses ownership, follow [`EXCEPTIONS.md`](EXCEPTIONS.md).
- A handoff is a checkpoint, not a stop — unless the next step is a hard gate.

## Workflow
1. Write the handoff from the template.
2. Update [`MASTER_STATE.md`](../roadmap/MASTER_STATE.md) so state is current.
3. Reference the target agent by name (from [`AGENTS.md`](AGENTS.md)).
4. Continue or stop per [`GATES.md`](GATES.md).

## Example
```
Handoff: Agent A → Agent B
- Goal: wire the new endpoint into the UI.
- Done: endpoint live (PR #120, merged). Contract in docs/api.md.
- Left: call it from the form; show errors.
- Blockers: none. Owned by B (frontend).
```

## Related files
- [`AGENTS.md`](AGENTS.md) · [`EXCEPTIONS.md`](EXCEPTIONS.md)
- [`templates/HANDOFF_TEMPLATE.md`](../templates/HANDOFF_TEMPLATE.md)
