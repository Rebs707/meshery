# ErrFlushMeshSyncForbiddenCode-1524

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1524` (`ErrFlushMeshSyncForbiddenCode-1524`)
- **Severity:** Alert

## Short description

Flushing MeshSync data is restricted to administrators

## Long description

Flushing deletes the MeshSync resources recorded for a cluster, so only a Workspace Admin, an Org Admin, or a Provider Admin may request it

## Probable cause

- The signed-in account does not hold a Workspace Admin, Org Admin, or Provider Admin role in any organization

## Suggested remediation

- Ask a Workspace Admin, Org Admin, or Provider Admin to flush the MeshSync data, or sign in with an account that holds one of those roles

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
