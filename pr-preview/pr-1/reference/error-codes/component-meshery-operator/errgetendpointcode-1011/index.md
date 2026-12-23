# ErrGetEndpointCode-1011

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1011` (`ErrGetEndpointCode-1011`)
- **Severity:** Alert

## Short description

Unable to derive the broker endpoint

## Probable cause

- The broker Service has no reachable internal or external address yet

## Suggested remediation

- Verify the broker Service exists and has assigned ports and an address; LoadBalancer addresses may still be pending

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
