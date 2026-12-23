# ErrFailedGetEphemeralPortCode-1077

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1077` (`ErrFailedGetEphemeralPortCode-1077`)
- **Severity:** Fatal

## Short description

Failed to get a free port

## Long description

Failed to start port-forwarding

## Probable cause

- Unable to provide a free port to connect to a kubernetes cluster

## Suggested remediation

- Ensure your Meshery Server is running,
- Ensure mesheryctl is connected to kubernetes cluster with `mesheryctl system check`

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
