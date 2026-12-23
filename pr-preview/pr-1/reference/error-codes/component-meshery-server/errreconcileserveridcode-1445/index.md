# ErrReconcileServerIDCode-1445

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1445` (`ErrReconcileServerIDCode-1445`)
- **Severity:** None

## Short description

Failed to reconcile the persisted Kubernetes server ID for the connection

## Probable cause

- The connection's persisted kubernetesServerId could not be read from or written to the connection store while syncing it with the live cluster's server ID.

## Suggested remediation

- Verify the connection still exists and Meshery can reach the provider's connection store. The reconcile is retried automatically on the next discovery cycle.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
