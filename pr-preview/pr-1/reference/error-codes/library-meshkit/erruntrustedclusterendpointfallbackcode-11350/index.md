# ErrUntrustedClusterEndpointFallbackCode-11350

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11350` (`ErrUntrustedClusterEndpointFallbackCode-11350`)
- **Severity:** None

## Short description

Using the exec credential plugin for an unrecognized cluster endpoint

## Probable cause

- The kubeconfig server is not an EKS or GKE control plane endpoint, or the kubeconfig disables TLS verification, uses http, or sets proxy-url
- For a GKE IP endpoint, no trusted project (the ADC project, GOOGLE_CLOUD_PROJECT or GOOGLE_PROJECT) was set, or the GKE API was unreachable, denied container.clusters.get and container.clusters.list, listed clusters only partially, or returned no cluster with this IP and CA certificate in those projects

## Suggested remediation

- No action is needed if the exec credential plugin is meant to authenticate
- To mint tokens in process, point the kubeconfig at the cluster's own EKS or GKE endpoint with TLS verification enabled
- For a GKE IP endpoint, grant the Meshery process container.clusters.get or container.clusters.list on the cluster project, and set GOOGLE_CLOUD_PROJECT to that project unless it is the ADC project

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
