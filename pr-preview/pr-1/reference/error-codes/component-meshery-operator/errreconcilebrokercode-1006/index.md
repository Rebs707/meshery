# ErrReconcileBrokerCode-1006

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1006` (`ErrReconcileBrokerCode-1006`)
- **Severity:** Alert

## Short description

Broker reconciliation failed

## Probable cause

- The NATS StatefulSet, Service, or ConfigMaps could not be created or updated

## Suggested remediation

- Check the operator RBAC and inspect the events on the owned objects in the broker namespace

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
