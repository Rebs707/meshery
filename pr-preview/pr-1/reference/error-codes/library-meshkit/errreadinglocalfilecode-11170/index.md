# ErrReadingLocalFileCode-11170

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11170` (`ErrReadingLocalFileCode-11170`)
- **Severity:** Alert

## Short description

error reading local file

## Probable cause

- File does not exist in the location (~/.kube/config)
- File is absent. Filename is not 'config'.
- Insufficient permissions to read file

## Suggested remediation

- Verify that the available kubeconfig is accessible by Meshery Server - verify sufficient file permissions (only needs read permission).

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
