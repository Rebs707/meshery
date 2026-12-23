# ErrGetMeshsyncCode-1001

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1001` (`ErrGetMeshsyncCode-1001`)
- **Severity:** Alert

## Short description

Unable to get the MeshSync resource

## Probable cause

- The MeshSync custom resource was deleted, or operator RBAC denies get/list/watch on meshsyncs

## Suggested remediation

- Confirm the MeshSync CR exists and that the operator's ClusterRole grants get/list/watch on meshsyncs.meshery.io

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
