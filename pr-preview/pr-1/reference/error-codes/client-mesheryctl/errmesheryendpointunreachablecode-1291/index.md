# ErrMesheryEndpointUnreachableCode-1291

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1291` (`ErrMesheryEndpointUnreachableCode-1291`)
- **Severity:** Alert

## Short description

Meshery endpoint is unreachable

## Long description

Unable to reach the Meshery UI endpoint in the Kubernetes cluster

## Probable cause

- None of the discovered internal, external, or Kubernetes API host endpoints for Meshery are reachable from this host

## Suggested remediation

- Run `mesheryctl system dashboard --port-forward` to access Meshery UI via port-forwarding

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
