# ErrOperatorControllersHelperCode-1474

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1474` (`ErrOperatorControllersHelperCode-1474`)
- **Severity:** Alert

## Short description

Unable to reach Meshery Operator lifecycle for this Kubernetes connection

## Probable cause

- The connection is not connected yet, or its state machine has not finished initializing.

## Suggested remediation

- Wait for the Kubernetes connection to reach the connected state, then retry.
- If it stays disconnected, check the connection's diagnostics for why its Kubernetes client could not be created.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
