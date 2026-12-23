# ErrWatchMeshsyncCRCode-1022

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1022` (`ErrWatchMeshsyncCRCode-1022`)
- **Severity:** Alert

## Short description

Error watching the MeshSync custom resource

## Probable cause

- The watch expired or the Kubernetes API server returned an error

## Suggested remediation

- No action is usually needed: MeshSync re-establishes the watch and rereads the custom resource

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
