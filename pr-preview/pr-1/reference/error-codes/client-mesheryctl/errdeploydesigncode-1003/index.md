# ErrDeployDesignCode-1003

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1003` (`ErrDeployDesignCode-1003`)
- **Severity:** Alert

## Short description

Deploying design failed

## Long description

Unable to deploy design due to error during the processing

## Probable cause

- File path or design name not provided.
- Meshery server failed to interact with the Kubernetes cluster.
- There was an error connecting to the selected target platform (i.e. Kubernetes cluster(s))..This connection might not be assigned to the selected environment.

## Suggested remediation

- Provide a valid file path/design name.
- Ensure the Meshery server can interact with the Kubernetes cluster.
- Check if the selected target platform is assigned to the current environment.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
