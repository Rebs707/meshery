# ErrInProcessGKEIPMintingCode-11352

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11352` (`ErrInProcessGKEIPMintingCode-11352`)
- **Severity:** None

## Short description

In-process GKE token minting is active for an IP endpoint

## Probable cause

- The kubeconfig names a GKE control plane by IP address, and the GKE API confirmed that IP and CA certificate belong to a cluster in the ADC project, GOOGLE_CLOUD_PROJECT or GOOGLE_PROJECT

## Suggested remediation

- No action is needed if this cluster should use in-process token minting
- To use the exec plugin for this context instead, disable in-process cloud auth for that context's kubeconfig user (every context sharing that user switches with it), or set MESHKIT_DISABLE_INPROCESS_CLOUD_AUTH=true for the whole process

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
