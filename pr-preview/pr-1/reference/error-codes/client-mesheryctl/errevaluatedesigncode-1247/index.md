# ErrEvaluateDesignCode-1247

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1247` (`ErrEvaluateDesignCode-1247`)
- **Severity:** Alert

## Short description

Design not specified for evaluation

## Long description

Exactly one of a design file path (-f) or a design ID must be provided, not both

## Probable cause

- A design must be specified either by file path (-f) or by ID as an argument, but not both simultaneously

## Suggested remediation

- Provide a design file using '-f' flag or pass a design ID as an argument (not both).
- Usage: mesheryctl design evaluate [ID] -o [output-file]
- mesheryctl design evaluate -f [file] -o [output-file]

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
