# ErrPatternDeployCode-1073

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1073` (`ErrPatternDeployCode-1073`)
- **Severity:** Alert

## Probable cause

- Connection Error: There was an error connecting to the selected target platform (i.e. Kubernetes cluster(s)).
- This connection might not be assigned to the selected environment.

## Suggested remediation

- Verify that the Kubernetes connection status is 'Connected' or try uploading a new kubeconfig.
- Assign the current Kubernetes connection to the selected environment.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
