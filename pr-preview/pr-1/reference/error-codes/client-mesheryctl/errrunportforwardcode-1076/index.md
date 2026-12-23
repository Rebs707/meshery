# ErrRunPortForwardCode-1076

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1076` (`ErrRunPortForwardCode-1076`)
- **Severity:** Fatal

## Short description

Failed to run port-forward

## Long description

Error running port-forward for Meshery

## Probable cause

- Meshery pod is not in running phase
- mesheryctl can't connect to kubernetes with client-go

## Suggested remediation

- Make sure Meshery pod exists and is in running state
- Check if mesheryctl is connected to kubernetes with `mesheryctl system check`

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
