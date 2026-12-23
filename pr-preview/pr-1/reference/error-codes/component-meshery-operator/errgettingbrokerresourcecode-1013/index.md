# ErrGettingBrokerResourceCode-1013

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1013` (`ErrGettingBrokerResourceCode-1013`)
- **Severity:** Alert

## Short description

Unable to get a broker-owned resource

## Probable cause

- The broker StatefulSet, Service, or ConfigMap lookup failed

## Suggested remediation

- Check the operator RBAC and confirm the resource exists in the broker namespace

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
