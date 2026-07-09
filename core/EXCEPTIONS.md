# Exceptions

## Purpose
The only way an agent may work inside an area it does not own: an explicit,
one-time authorization.

## Rules
- Default is **no**. Cross-ownership work is forbidden without authorization.
- An exception is **explicit, scoped, and one-time**. It names the agent, the
  area, the reason, and the limit.
- The exception does not transfer ownership. When done, ownership is unchanged.
- Record the exception (a note in the PR or state file) so it is auditable.
- Anything risky inside the exception (a gate) still stops. See [`GATES.md`](GATES.md).

## Workflow
1. Agent hits a boundary it must cross.
2. It requests an exception using the template.
3. A human (or the owning agent, per project rule) grants it, scoped.
4. Agent does only the authorized change, then returns to its own area.

## Example
> Frontend agent needs a one-line backend fix to unblock the UI. It requests an
> exception. Granted: "one change in `server/routes.ts`, this task only." It
> makes exactly that change via PR, then stops crossing.

## Related files
- [`OWNERSHIP.md`](OWNERSHIP.md) · [`CONFLICTS.md`](CONFLICTS.md)
- [`templates/EXCEPTION_AUTHORIZATION_TEMPLATE.md`](../templates/EXCEPTION_AUTHORIZATION_TEMPLATE.md)
