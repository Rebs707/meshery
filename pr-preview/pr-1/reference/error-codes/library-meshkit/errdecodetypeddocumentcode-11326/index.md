# ErrDecodeTypedDocumentCode-11326

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11326` (`ErrDecodeTypedDocumentCode-11326`)
- **Severity:** Alert

## Short description

Unable to decode validated document

## Probable cause

- The document is valid against the schema but could not be decoded into the requested Go type

## Suggested remediation

- Ensure the destination Go type matches the target schema model

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
