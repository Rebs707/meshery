# ErrMeshsyncReconcileCode-1442

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1442` (`ErrMeshsyncReconcileCode-1442`)
- **Severity:** Alert

## Short description

Failed to reconcile MeshSync deployment mode

## Probable cause

- The connection's state machine or Kubernetes controllers may not be ready, or the cluster is unreachable

## Suggested remediation

- Ensure the connection is connected and the cluster is reachable, then retry the mode change

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
