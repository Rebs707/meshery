# ErrDetectServiceForDeploymentImageCode-1146

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1146` (`ErrDetectServiceForDeploymentImageCode-1146`)
- **Severity:** Alert

## Short description

Unable to detect service for deployment image

## Probable cause

- Kubernetes API server might not be reachable from the Meshery server
- Requested resource might not be available

## Suggested remediation

- Make sure kubernetes API server is reachable from meshery server
- Make sure you are requesting for a valid resource

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
