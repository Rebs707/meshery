# ErrOperatorHandlerNotAttachedCode-1465

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1465` (`ErrOperatorHandlerNotAttachedCode-1465`)
- **Severity:** Alert

## Short description

No Meshery Operator controller handler is attached

## Probable cause

- The connection's kubeconfig could not be generated, or the Kubernetes client could not be created.

## Suggested remediation

- Reconnect the Kubernetes connection and retry; the configuration is re-applied on connect.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
