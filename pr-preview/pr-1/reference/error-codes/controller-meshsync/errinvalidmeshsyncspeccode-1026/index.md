# ErrInvalidMeshsyncSpecCode-1026

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1026` (`ErrInvalidMeshsyncSpecCode-1026`)
- **Severity:** Alert

## Short description

Invalid MeshSync custom resource spec

## Long description

Unable to convert MeshSync custom resource spec to map

## Probable cause

- The MeshSync custom resource spec has an unexpected type or schema

## Suggested remediation

- Confirm that the meshsyncs.meshery.io CRD and meshery-meshsync custom resource match the expected schema

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
