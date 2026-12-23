# ErrTargetNotFoundCode-1509

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1509` (`ErrTargetNotFoundCode-1509`)
- **Severity:** Alert

## Short description

Console target not found

## Probable cause

- The resource was deleted or renamed after the client last listed it.
- The namespace or name in the request is misspelled.
- The connection's credentials do not grant visibility of the resource.

## Suggested remediation

- Refresh the resource list and retry against a resource that still exists.
- Verify the namespace and name, and that the connection's credentials can read the resource.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
