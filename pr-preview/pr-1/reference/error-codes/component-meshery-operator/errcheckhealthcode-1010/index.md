# ErrCheckHealthCode-1010

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1010` (`ErrCheckHealthCode-1010`)
- **Severity:** Alert

## Short description

Workload health check failed

## Probable cause

- The StatefulSet or Deployment has not reached its desired ReadyReplicas

## Suggested remediation

- Inspect the pod status and events for the workload; the controller will requeue and retry

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
