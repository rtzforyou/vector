# Architecture

## Purpose
Generic guidance on how to shape a system so agents can work on it safely and in
parallel.

## Rules
- **Clear layers.** Separate presentation, business logic, and data.
- **Clear boundaries.** Each module exposes a small, documented interface.
- **One owner per module.** Ownership maps to the interface, not the internals.
- **Stable contracts.** Interfaces change deliberately; document breaking changes.
- **Depend inward.** Presentation depends on logic; logic depends on data — not
  the reverse.
- **Isolate side effects** (I/O, network, payments) behind clear entry points.
- **Prefer composition over hidden coupling.** No module reaches into another's
  internals.

## Workflow
1. Identify the layers and modules for the work.
2. Confirm the change stays within one module's interface where possible.
3. If it changes a contract, that may be an architecture decision → record an ADR
   and treat as a hard gate. See [`ADR_POLICY.md`](ADR_POLICY.md).

## Example
> A new feature needs data + logic + UI. The agent adds the data field, exposes
> it through the logic layer's interface, and renders it in the UI — three small
> PRs, boundaries intact.

## Related files
- [`PRINCIPLES.md`](PRINCIPLES.md) · [`FRONTEND_BACKEND_BOUNDARIES.md`](FRONTEND_BACKEND_BOUNDARIES.md)
- [`ADR_POLICY.md`](ADR_POLICY.md)
