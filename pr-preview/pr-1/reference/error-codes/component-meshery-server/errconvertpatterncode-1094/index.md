# ErrConvertPatternCode-1094

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1094` (`ErrConvertPatternCode-1094`)
- **Severity:** Alert

## Short description

Failed to migrate design to current schema version

## Probable cause

- The persisted design is in an older schema version (e.g. v1alpha2) whose ConvertFrom path rejected one of its fields.
- A field present in the older schema has no clean mapping to the current v1beta3 PatternFile shape.

## Suggested remediation

- Inspect server logs for the underlying conversion error. If the design is irrecoverable, re-import its source content via the design import endpoint, which re-runs the full conversion pipeline.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
