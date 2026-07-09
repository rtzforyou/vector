# Frontend / Backend Boundaries

## Purpose
Draw a clear line so two agents can work on UI and logic in parallel without
stepping on each other.

## Rules
- **Backend owns business rules, validation, and data access.**
- **Frontend owns presentation and interaction.**
- The frontend **never** re-implements a business rule; it calls the backend.
- The backend **never** returns presentation-only concerns (styling, layout).
- They meet at a **documented contract** (API/interface). Contract changes are
  deliberate and may be an architecture decision. See [`ADR_POLICY.md`](ADR_POLICY.md).
- Never trust input from the client; validate on the backend. See
  [`SECURITY.md`](SECURITY.md).

## Workflow
1. Agree the contract (shape of request/response).
2. Backend implements and documents it.
3. Frontend consumes it and handles loading/error/empty states.
4. Changes to the contract go through the owning agent.

## Example
> "Can this user delete a record?" is decided on the **backend**. The frontend
> only shows or hides the button based on the backend's answer — it never makes
> the security decision itself.

## Related files
- [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`SECURITY.md`](SECURITY.md)
- [`core/OWNERSHIP.md`](../core/OWNERSHIP.md)
