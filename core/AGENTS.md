# Agents

## Purpose
The registry of every agent on the project: name, role, and one-line scope.
This is the answer to the onboarding question **"How many AI agents are working
on this project?"**

## Rules
- Every agent has a unique **name**, a **role**, and a **scope**.
- One role owns each area. Two agents never own the same files.
- If only one agent exists, it owns everything but still follows gates and
  checkpoints.
- Keep this file short. Detailed boundaries live in [`OWNERSHIP.md`](OWNERSHIP.md).

## Workflow
1. Decide how many agents the project needs.
2. Give each a name and role.
3. Write one scope line each.
4. Fill ownership in [`OWNERSHIP.md`](OWNERSHIP.md).

## Example
| Agent | Role | Scope (one line) |
|-------|------|------------------|
| Agent A | Backend / platform | Server logic, data, security, infra. |
| Agent B | Frontend | UI, components, presentation. |
| Agent C | Docs / coordination | Documentation, roadmap upkeep, reviews. |

Single-agent version:

| Agent | Role | Scope |
|-------|------|-------|
| Agent A | Full stack | Everything; still obeys gates and checkpoints. |

## Related files
- [`OWNERSHIP.md`](OWNERSHIP.md) · [`CONFLICTS.md`](CONFLICTS.md)
- [`templates/AGENT_TEMPLATE.md`](../templates/AGENT_TEMPLATE.md)
