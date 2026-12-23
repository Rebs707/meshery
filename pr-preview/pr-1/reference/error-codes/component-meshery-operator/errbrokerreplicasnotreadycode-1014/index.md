# ErrBrokerReplicasNotReadyCode-1014

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1014` (`ErrBrokerReplicasNotReadyCode-1014`)
- **Severity:** Alert

## Short description

Broker replicas are not ready

## Probable cause

- The NATS StatefulSet has not reached its desired ReadyReplicas

## Suggested remediation

- Inspect the StatefulSet pod status and events; the controller will requeue and retry

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
