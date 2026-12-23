# ErrCleanupBrokerCode-1022

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1022` (`ErrCleanupBrokerCode-1022`)
- **Severity:** Alert

## Short description

Unable to clean up obsolete Broker resources

## Probable cause

- The operator could not inspect or delete obsolete broker workloads and services during an upgrade

## Suggested remediation

- Inspect the Broker Cleanup condition and operator logs, and confirm RBAC permits listing MeshSync deployments and deleting broker StatefulSets and Services

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
