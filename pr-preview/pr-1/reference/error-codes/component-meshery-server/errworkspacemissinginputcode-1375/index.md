# ErrWorkspaceMissingInputCode-1375

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1375` (`ErrWorkspaceMissingInputCode-1375`)
- **Severity:** Alert

## Short description

Invalid input for workspace operation

## Long description

a required workspace input was not provided (orgId is required; workspaceId is required for single-workspace operations)

## Probable cause

- Required workspace input values were not provided for this operation.

## Suggested remediation

- Ensure orgId is provided as a query parameter (and workspaceId is provided in the URL path for single-workspace operations).

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
