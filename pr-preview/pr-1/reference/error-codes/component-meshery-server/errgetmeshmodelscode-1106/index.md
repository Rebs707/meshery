# ErrGetMeshModelsCode-1106

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1106` (`ErrGetMeshModelsCode-1106`)
- **Severity:** Alert

## Short description

could not get meshmodel entities

## Probable cause

- The registry datastore could not be read
- Meshmodel entity could not be converted into valid json

## Suggested remediation

- Check that the Meshery datastore is reachable and not locked, then retry
- If the failure persists, check the Meshery server logs for the underlying database error

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
