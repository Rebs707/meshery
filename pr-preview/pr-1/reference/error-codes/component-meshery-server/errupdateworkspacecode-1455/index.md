# ErrUpdateWorkspaceCode-1455

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1455` (`ErrUpdateWorkspaceCode-1455`)
- **Severity:** Alert

## Short description

Unable to update the workspace

## Probable cause

- Your account does not have permission to modify this workspace.
- The workspace has been deleted, or another name in the organization conflicts with the new one.
- The provider could not be reached or rejected the request.

## Suggested remediation

- Confirm your role grants write access to this workspace and that the new name is unique within the organization. The workspace was NOT updated - retry after resolving the cause.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
