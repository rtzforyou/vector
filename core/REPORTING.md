# Reporting

## Purpose
A report is a short, scannable summary of what an agent did. It is a checkpoint
that keeps humans and other agents in sync — not a stop.

## Rules
- Keep it short. Bullet points over paragraphs.
- Always state: what changed, where, how to verify, and any pending risk.
- Link artifacts (PRs, files) instead of pasting large content.
- One report per meaningful unit of work (task, epic, or session).
- Never hide failures. If a test failed or a step was skipped, say so.

## Workflow
1. Finish a unit of work.
2. Write the report using the template.
3. Save it where the project keeps reports (e.g. a `reports/` folder).
4. Continue working.

## Example
```
Report — Epic 4, task 2
- Changed: added input validation in web/forms/ (PR #123, draft).
- Verify: run the form; empty submit now shows an error.
- Tests: unit added, all green.
- Pending risk: none. Next: task 3 (no gate) → continuing.
```

## Related files
- [`CHECKPOINTS.md`](CHECKPOINTS.md) · [`templates/REPORT_TEMPLATE.md`](../templates/REPORT_TEMPLATE.md)
