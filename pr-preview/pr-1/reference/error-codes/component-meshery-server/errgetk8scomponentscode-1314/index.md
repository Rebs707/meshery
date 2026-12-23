# ErrGetK8sComponentsCode-1314

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1314` (`ErrGetK8sComponentsCode-1314`)
- **Severity:** Alert

## Short description

Could not get K8s components for registration

## Probable cause

- Invalid kubeconfig
- Filters passed incorrectly in config
- Could not fetch API resources from Kubernetes server

## Suggested remediation

- Make sure that the configuration filters passed are in accordance with output from /openapi/v2

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
