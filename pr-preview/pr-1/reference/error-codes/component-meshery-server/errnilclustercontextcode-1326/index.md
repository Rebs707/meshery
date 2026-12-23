# ErrNilClusterContextCode-1326

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1326` (`ErrNilClusterContextCode-1326`)
- **Severity:** Alert

## Short description

Nil context generated from in cluster config

## Probable cause

- No contexts detected in the in-cluster kubeconfig.

## Suggested remediation

- Ensure Meshery is deployed with a valid service account in a Kubernetes cluster.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
