# ErrGetClusterIDCode-11353

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11353` (`ErrGetClusterIDCode-11353`)
- **Severity:** Alert

## Short description

Failed to resolve Kubernetes cluster ID

## Long description

Failed to retrieve the kube-system namespace UID.

## Probable cause

- The Kubernetes API server may be unreachable, or the credentials may lack permission to read the kube-system namespace.

## Suggested remediation

- Verify that the cluster is reachable and that the configured credentials have permission to get the kube-system namespace.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
