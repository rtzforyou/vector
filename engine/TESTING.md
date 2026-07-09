# Testing

## Purpose
Enough testing to change code with confidence, without over-engineering.

## Rules
- **Test behavior, not implementation details.**
- **Cover the risk:** business rules, edge cases, and past bugs.
- **A change ships with its tests** in the same PR.
- **Don't mark a task done on red.** If tests fail, say so and fix or report.
- **Keep tests fast and deterministic.** No flaky, time-dependent tests.
- **Verify before "ready".** Run the build and the relevant tests locally.

## Workflow
1. Identify the behavior and its edge cases.
2. Write or update tests.
3. Run them; make them green.
4. Include them in the PR.
5. Report results honestly. See [`core/REPORTING.md`](../core/REPORTING.md).

## Example
> A bug let empty input through. The fix adds validation **and** a test for the
> empty-input case, so the bug cannot return silently.

## Related files
- [`IMPLEMENTATION.md`](IMPLEMENTATION.md) · [`OBSERVABILITY.md`](OBSERVABILITY.md)
