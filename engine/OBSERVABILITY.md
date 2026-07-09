# Observability

## Purpose
Make the system's behavior visible so failures are never silent.

## Rules
- **No silent failures.** Every error is logged or surfaced.
- **Structured logs** for anything important: an event name plus context.
- **Log the "why not"**, not only the "what". Record why an action was skipped.
- **Never log secrets or sensitive data.** See [`SECURITY.md`](SECURITY.md).
- **Prefer stable event codes** over free text, so logs are searchable. See
  [`ID_AND_LABEL_RULES.md`](ID_AND_LABEL_RULES.md).
- **Make key states visible to users** where relevant (e.g. connected, pending,
  error), based on real status, not stale cache.

## Workflow
1. For each important action, decide what to log on success and failure.
2. Use a stable event code + minimal context.
3. Ensure errors reach a log or the user; none vanish.
4. Confirm no secret is in the log.

## Example
```
log({ event: "task_skipped", reason: "no_eligible_work", agent: "A" })
```
The reason is a stable code, easy to search and count.

## Related files
- [`SECURITY.md`](SECURITY.md) · [`TESTING.md`](TESTING.md)
