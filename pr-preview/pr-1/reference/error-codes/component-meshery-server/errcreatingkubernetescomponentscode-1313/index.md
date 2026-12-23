# ErrCreatingKubernetesComponentsCode-1313

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1313` (`ErrCreatingKubernetesComponentsCode-1313`)
- **Severity:** Alert

## Probable cause

- component generation was canceled due to deletion or reload of K8s context
- Invalid kubeconfig
- Filters passed incorrectly in config
- Could not fetch API resources from Kubernetes server

## Suggested remediation

- If there is the log "Starting to register ..." for the same contextID after this error means that for some reason the context was reloaded which caused this run to abort. In that case, this error can be ignored.
- Make sure that the configuration filters passed are in accordance with output from /openapi/v2

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
