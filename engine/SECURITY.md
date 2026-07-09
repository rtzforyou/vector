# Security

## Purpose
Baseline security rules that apply to any project. Security changes are hard
gates.

## Rules
- **Never trust client input.** Validate and authorize on the backend.
- **Least privilege.** Grant the minimum access needed.
- **Secrets never ship to the client** or into version control. Use environment
  configuration.
- **Enforce access on every request**, not just in the UI.
- **Public endpoints** validate their own caller and never accept identity
  (user/tenant/owner IDs) from the request body — resolve identity server-side.
- **Auth / access-control changes are hard gates.** See [`core/GATES.md`](../core/GATES.md).
- **Log security-relevant events** without logging secrets. See
  [`OBSERVABILITY.md`](OBSERVABILITY.md).

## Workflow
1. Identify the trust boundary for the change.
2. Authorize on the server; validate all input.
3. Keep secrets in config, out of code and client bundles.
4. For any auth/permission change, stop at the gate and get review.

## Example
> A public form endpoint must not accept `owner_id` from the body — an attacker
> could target another owner. It looks up the owner server-side from a validated
> token instead.

## Related files
- [`FRONTEND_BACKEND_BOUNDARIES.md`](FRONTEND_BACKEND_BOUNDARIES.md) · [`DATA.md`](DATA.md)
- [`core/GATES.md`](../core/GATES.md)
