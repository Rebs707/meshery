# ErrSaveWorkspaceCode-1454

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1454` (`ErrSaveWorkspaceCode-1454`)
- **Severity:** Alert

## Short description

Unable to create the workspace

## Probable cause

- Your account does not have permission to create workspaces in this organization.
- A workspace with the same name already exists in this organization.
- The organization identifier is missing or does not exist.
- The provider could not be reached or rejected the request.

## Suggested remediation

- Confirm your role in the selected organization grants permission to create workspaces, and that the workspace name is not already in use. The workspace was NOT created - retry after resolving the cause.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
