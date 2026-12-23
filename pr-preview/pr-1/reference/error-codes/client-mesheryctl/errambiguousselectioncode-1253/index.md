# ErrAmbiguousSelectionCode-1253

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1253` (`ErrAmbiguousSelectionCode-1253`)
- **Severity:** Alert

## Short description

Ambiguous match, and no terminal to resolve it on

## Probable cause

- The command is running in a script, pipeline or CI job where stdin or stdout is redirected

## Suggested remediation

- Identify the item by its unique ID instead of its name
- Narrow the search so exactly one item matches

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
