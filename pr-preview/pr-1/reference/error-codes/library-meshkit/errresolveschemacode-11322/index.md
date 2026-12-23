# ErrResolveSchemaCode-11322

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11322` (`ErrResolveSchemaCode-11322`)
- **Severity:** Alert

## Short description

Unable to resolve schema

## Probable cause

- The supplied schemaVersion is not registered
- The document type was not provided as a fallback

## Suggested remediation

- Use one of the built-in Meshery schema versions
- Register a custom schema location before validating custom document types

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
