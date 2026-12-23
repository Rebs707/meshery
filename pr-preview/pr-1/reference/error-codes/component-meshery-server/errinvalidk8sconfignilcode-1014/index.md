# ErrInvalidK8SConfigNilCode-1014

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1014` (`ErrInvalidK8SConfigNilCode-1014`)
- **Severity:** Alert

## Short description

No valid Kubernetes config found. Make sure to pass contextIDs in query parameters.

## Long description

Kubernetes config is not initialized with Meshery

## Probable cause

- Kubernetes config is not accessible to Meshery or not valid

## Suggested remediation

- Upload your Kubernetes config via the settings dashboard. If uploaded, wait for a minute for it to get initialized

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
