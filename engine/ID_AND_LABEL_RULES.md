# ID and Label Rules

## Purpose
Separate the values logic depends on (IDs/codes) from the text humans read
(labels). This is one of Vector's most important rules.

## Rules
- **Logic uses stable IDs or codes.** Never branch on displayed text.
- **Labels are for humans only.** They can change or be translated freely.
- A stable ID never changes meaning once used in logic.
- Map ID → label at the edge (UI/report), not in business rules.
- Enums/statuses are codes (`stage_won`), never words (`"Won"`).
- If you must compare, compare IDs. Comparing labels is a bug.

## Workflow
1. Define the code/ID for each state or entity.
2. Write all conditions against the code.
3. Resolve the code to a label only when showing it.
4. Keep the code ↔ label mapping in one place.

## Example
```
# Wrong: breaks when text changes or is translated
if deal.stage_label == "Won": pay_commission()

# Right: stable code drives logic
if deal.stage_code == "stage_won": pay_commission()
```

## Related files
- [`TRANSLATION_RULES.md`](TRANSLATION_RULES.md) · [`PRINCIPLES.md`](PRINCIPLES.md)
