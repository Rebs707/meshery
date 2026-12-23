# ErrModelNotFoundCode-1254

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1254` (`ErrModelNotFoundCode-1254`)
- **Severity:** Alert

## Short description

Selected model not found

## Probable cause

- The model name does not match any entry in the CSV's "model" column, or contains a typo

## Suggested remediation

- Check the model name against the "model" column in your Models CSV, or omit --model to generate all eligible models

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
