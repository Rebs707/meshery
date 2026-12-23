# ErrUpdateSchemaCode-11158

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11158` (`ErrUpdateSchemaCode-11158`)
- **Severity:** Alert

## Short description

Failed to update schema properties for

## Probable cause

- Incorrect type assertion
- Selector.Unquoted might have been invoked on non-string label
- error during conversion from cue.Selector to string

## Suggested remediation

- Ensure correct type assertion
- Perform appropriate conversion from cue.Selector to string
- Verify CRD has valid schema

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
