# Glossary

Shared vocabulary for Vector. Keep terms consistent across all documents.

- **Agent** — an AI worker with a name, a role, and an ownership area.
- **Role** — what an agent is responsible for (e.g. backend, frontend, docs).
- **Ownership** — the files/areas an agent may change. See
  [`core/OWNERSHIP.md`](core/OWNERSHIP.md).
- **Forbidden area** — files an agent must never change directly.
- **START** — the protocol every agent runs before working.
  See [`core/START.md`](core/START.md).
- **Checkpoint** — a safe save point: a draft PR, a report, or a state update.
  Not a stop. See [`core/CHECKPOINTS.md`](core/CHECKPOINTS.md).
- **Hard gate** — a point where an agent must stop and wait for a human.
  See [`core/GATES.md`](core/GATES.md).
- **Draft PR** — a pull request opened as a checkpoint, not yet requesting merge.
- **Report** — a short written summary of work done. A checkpoint.
- **Handoff** — passing work or context to another agent.
  See [`core/HANDOFF.md`](core/HANDOFF.md).
- **Exception authorization** — explicit, one-time permission to cross ownership.
  See [`core/EXCEPTIONS.md`](core/EXCEPTIONS.md).
- **ADR** — Architecture Decision Record. See [`engine/ADR_POLICY.md`](engine/ADR_POLICY.md).
- **Roadmap** — the overall plan. See [`roadmap/ROADMAP.md`](roadmap/ROADMAP.md).
- **Phase** — a large stage of the roadmap.
- **Zone** — an area of the product a phase touches.
- **Epic** — a group of related tasks with one goal.
- **Task** — the smallest unit of tracked work.
- **MASTER_STATE** — the single current-truth file for the project.
- **NEXT_ACTIONS** — the freshest instruction file; overrides stale plans.
- **Execution queue** — the ordered list of eligible next work.
- **Eligible task** — a task an agent may start now: in its ownership, not
  blocked, not behind a gate.
- **Stable ID / code** — a value logic depends on, never a translated label.
  See [`engine/ID_AND_LABEL_RULES.md`](engine/ID_AND_LABEL_RULES.md).
- **Source of truth** — the one place a fact is owned; everything else derives.

## Related files
- [`README.md`](README.md) · [`NAVIGATION.md`](NAVIGATION.md)
