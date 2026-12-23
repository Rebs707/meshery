# ErrEmptyMeshSyncHandlerCode-1441

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1441` (`ErrEmptyMeshSyncHandlerCode-1441`)
- **Severity:** Alert

## Short description

MeshSync data flush skipped: database handler is not usable

## Long description

The MeshSync database handler is nil, or its underlying database connection is not initialized

## Probable cause

- Meshery Database handler is not accessible to perform operations
- Meshery Database is crashed or not reachable

## Suggested remediation

- Restart Meshery Server
- Verify that Meshery Server can reach the database

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
