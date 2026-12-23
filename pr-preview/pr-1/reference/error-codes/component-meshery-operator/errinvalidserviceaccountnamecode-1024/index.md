# ErrInvalidServiceAccountNameCode-1024

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1024` (`ErrInvalidServiceAccountNameCode-1024`)
- **Severity:** Alert

## Short description

Invalid MeshSync ServiceAccount name

## Probable cause

- The MESHSYNC_SERVICE_ACCOUNT environment variable on the meshery-operator Deployment is not a valid Kubernetes ServiceAccount name (a DNS-1123 subdomain)

## Suggested remediation

- Set MESHSYNC_SERVICE_ACCOUNT to the ServiceAccount MeshSync should run under (meshery-meshsync for the meshery-operator chart and config/default), or unset it to use the operator's own ServiceAccount

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
