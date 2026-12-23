# ErrMeshsyncReplicasNotReadyCode-1019

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1019` (`ErrMeshsyncReplicasNotReadyCode-1019`)
- **Severity:** Alert

## Short description

MeshSync replicas are not ready

## Probable cause

- The MeshSync Deployment has not reached its desired ReadyReplicas

## Suggested remediation

- Inspect the Deployment pod status and events; the controller will requeue and retry

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
