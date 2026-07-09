# ADR Policy

## Purpose
Record architecture decisions so they are not re-argued and everyone knows why
the system is shaped as it is.

## Rules
- Write an **ADR** for any decision that shapes the system long-term: a new
  boundary, a contract change, a technology choice, a trade-off.
- An architecture decision is a **hard gate** — pause and record it before
  building on it. See [`core/GATES.md`](../core/GATES.md).
- One decision per ADR. Keep it short.
- ADRs are **append-only**: to change one, add a new ADR that supersedes it.
- Number ADRs in order (`ADR-0001`, `ADR-0002`, …).

## Workflow
1. Recognize you're making a lasting decision.
2. Draft the ADR from the template.
3. Get agreement (human or coordination agent).
4. Save it; reference it from affected docs/PRs.
5. Build on the decision.

## Example
> Choosing to split a module into two services is lasting. The agent stops,
> writes `ADR-0007` (context, decision, alternatives, consequences), gets a yes,
> then implements.

## Related files
- [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`templates/ADR_TEMPLATE.md`](../templates/ADR_TEMPLATE.md)
