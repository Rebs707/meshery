# ErrDeployControllerCode-11142

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11142` (`ErrDeployControllerCode-11142`)
- **Severity:** Alert

## Short description

Error deploying Meshery Operator

## Probable cause

- Meshery Server could not connect to the Kubernetes cluster. Meshery Operator  was not deployed
- Insufficient file permission to read kubeconfig

## Suggested remediation

- Verify that the available kubeconfig is accessible by Meshery Server - verify sufficient file permissions (only needs read permission)

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
