# ErrNilMeshsyncCRCode-1025

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1025` (`ErrNilMeshsyncCRCode-1025`)
- **Severity:** Alert

## Short description

MeshSync custom resource is nil

## Long description

Received a nil MeshSync custom resource when parsing watch-list configuration

## Probable cause

- The MeshSync custom resource could not be retrieved or decoded

## Suggested remediation

- Confirm that the meshsyncs.meshery.io CRD and meshery-meshsync custom resource are present in the cluster

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
