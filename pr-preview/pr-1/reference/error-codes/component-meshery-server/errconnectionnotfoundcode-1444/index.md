# ErrConnectionNotFoundCode-1444

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1444` (`ErrConnectionNotFoundCode-1444`)
- **Severity:** Alert

## Long description

The provider returned no connection for the given id without reporting an error.

## Probable cause

- The connection may have been deleted, or the persisted record is missing.

## Suggested remediation

- Reinitialise the connection, or verify the connection id exists in the provider.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
