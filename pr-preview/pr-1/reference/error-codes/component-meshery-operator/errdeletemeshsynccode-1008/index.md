# ErrDeleteMeshsyncCode-1008

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1008` (`ErrDeleteMeshsyncCode-1008`)
- **Severity:** Alert

## Short description

Unable to delete the MeshSync workload

## Probable cause

- Owned MeshSync objects could not be deleted during finalization

## Suggested remediation

- Inspect the MeshSync finalizers and confirm the operator RBAC grants delete on deployments

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
