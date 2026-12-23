# ErrCreatingDeployResponseStreamCode-1025

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1025` (`ErrCreatingDeployResponseStreamCode-1025`)
- **Severity:** Fatal

## Short description

Error creating deploy event response stream

## Probable cause

- Unable convert a connection to a stream of server sent events

## Suggested remediation

- Ensure your connection is valid and verify the status of the Meshery server with `mesheryctl system status`.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
