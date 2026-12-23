# ErrDeleteBrokerCode-1009

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1009` (`ErrDeleteBrokerCode-1009`)
- **Severity:** Alert

## Short description

Unable to delete the Broker workload

## Probable cause

- Owned broker objects could not be deleted during finalization

## Suggested remediation

- Inspect the Broker finalizers and confirm the operator RBAC grants delete on statefulsets, services, and configmaps

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
