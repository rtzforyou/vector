# Translation Rules

## Purpose
Keep all human-facing text in translation keys, so the product can speak any
language without touching logic.

## Rules
- **UI text comes from translation keys**, never hardcoded strings in components.
- A key is a stable ID; its value is the translated text. See
  [`ID_AND_LABEL_RULES.md`](ID_AND_LABEL_RULES.md).
- **Logic never reads translated text** to make decisions.
- Every user-visible string has a key in every supported language.
- Missing translations fall back predictably (e.g. to a default language), never
  to a crash or a blank.
- Keys live in one source per language; components reference keys.

## Workflow
1. Add a key for each new visible string.
2. Provide the text for each supported language.
3. Reference the key in the UI.
4. Keep decisions on codes/IDs, not on the rendered text.

## Example
```
# Component
label = t("dashboard.title")   # key, not "Dashboard"

# Logic stays on codes
if user.plan_code == "plan_pro": show_pro_widgets()
```

## Related files
- [`ID_AND_LABEL_RULES.md`](ID_AND_LABEL_RULES.md) · [`FRONTEND_BACKEND_BOUNDARIES.md`](FRONTEND_BACKEND_BOUNDARIES.md)
