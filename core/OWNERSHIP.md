# Ownership

## Purpose
Defines exactly what each agent may change and what it must never touch. This
prevents duplicate work and unsafe edits.

## Rules
- Each area has **one owner**.
- An agent changes only files in its owned areas.
- **Forbidden areas** are never edited directly, even to "fix quickly".
- To cross a boundary, get an explicit exception. See [`EXCEPTIONS.md`](EXCEPTIONS.md).
- Shared files (e.g. roadmap state) have a named owner for edits; others propose
  changes via that owner or a PR.
- When ownership is unclear, that is a hard gate — stop and ask. See
  [`GATES.md`](GATES.md).

## Workflow
1. List the project's areas (backend, frontend, data, docs, infra, etc.).
2. Assign one owner per area.
3. List forbidden areas per agent.
4. Name the owner of each shared file.

## Example
| Area | Owner | Others may |
|------|-------|-----------|
| `server/`, `api/` | Agent A | read, propose via PR |
| `web/`, `ui/` | Agent B | read, propose via PR |
| `docs/`, `roadmap/` | Agent C | read; A/B propose |
| migrations, secrets | Agent A | **forbidden** to others |

Forbidden example: Agent B never edits `server/` — even a one-line fix goes to
Agent A or through an exception.

## Related files
- [`AGENTS.md`](AGENTS.md) · [`EXCEPTIONS.md`](EXCEPTIONS.md) · [`CONFLICTS.md`](CONFLICTS.md)
