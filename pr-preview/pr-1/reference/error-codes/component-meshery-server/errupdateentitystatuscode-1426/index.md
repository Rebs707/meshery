# ErrUpdateEntityStatusCode-1426

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1426` (`ErrUpdateEntityStatusCode-1426`)
- **Severity:** Alert

## Short description

Failed to update entity status

## Probable cause

- The entity ID does not exist in the registry.
- The registry's persistence layer rejected the status update — typically a database connection or transaction failure.

## Suggested remediation

- Verify the entity ID exists by listing the entities of the same type. If it does, retry the request and inspect server logs for the underlying registry error.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
