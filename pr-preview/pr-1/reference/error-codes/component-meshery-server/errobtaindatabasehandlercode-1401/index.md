# ErrObtainDatabaseHandlerCode-1401

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1401` (`ErrObtainDatabaseHandlerCode-1401`)
- **Severity:** Alert

## Short description

Failed to obtain database handler

## Long description

Provider returned a nil generic persister

## Probable cause

- The configured provider does not expose a persister, or initialization has not completed

## Suggested remediation

- Verify the active provider supports system database reset and that the server is fully initialized

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
