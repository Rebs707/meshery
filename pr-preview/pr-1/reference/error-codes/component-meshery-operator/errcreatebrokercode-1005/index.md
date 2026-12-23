# ErrCreateBrokerCode-1005

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1005` (`ErrCreateBrokerCode-1005`)
- **Severity:** Alert

## Short description

Unable to create the Broker workload

## Probable cause

- The NATS StatefulSet, Service, or ConfigMaps could not be created

## Suggested remediation

- Check the operator RBAC and inspect the events on the owned objects in the broker namespace

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
