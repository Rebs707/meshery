# ErrGetBrokerCode-1004

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1004` (`ErrGetBrokerCode-1004`)
- **Severity:** Alert

## Short description

Unable to get the Broker resource

## Probable cause

- The Broker custom resource was deleted, or operator RBAC denies get/list/watch on brokers

## Suggested remediation

- Confirm the Broker CR exists and that the operator's ClusterRole grants get/list/watch on brokers.meshery.io

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
