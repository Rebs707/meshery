# ErrNoMeshSyncCode-1192

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1192` (`ErrNoMeshSyncCode-1192`)
- **Severity:** Alert

## Short description

MeshSync disabled

## Long description

MeshSync custom controller is not running in your kubernetes cluster

## Probable cause

- Meshery Operator is not running in your cluster or is crashing

## Suggested remediation

- Enable Meshery Operator from the settings page in the UI
- Check for logs in the meshery-operator pods from inside the application for more information

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
