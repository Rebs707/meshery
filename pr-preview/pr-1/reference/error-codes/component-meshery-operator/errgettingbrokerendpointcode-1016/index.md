# ErrGettingBrokerEndpointCode-1016

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1016` (`ErrGettingBrokerEndpointCode-1016`)
- **Severity:** Alert

## Short description

Unable to get the broker endpoint

## Probable cause

- The broker Service is not yet reachable or has no assigned address

## Suggested remediation

- Verify the broker Service and its ports; a pending LoadBalancer address resolves on a later reconcile

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
