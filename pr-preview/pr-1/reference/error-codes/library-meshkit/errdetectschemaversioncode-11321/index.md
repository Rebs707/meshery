# ErrDetectSchemaVersionCode-11321

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11321` (`ErrDetectSchemaVersionCode-11321`)
- **Severity:** Alert

## Short description

Unable to detect schemaVersion

## Long description

The supplied document does not declare schemaVersion

## Probable cause

- The validator can only auto-detect schemas for documents that include schemaVersion

## Suggested remediation

- Provide Ref{Type: ...} explicitly when validating documents without schemaVersion

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
