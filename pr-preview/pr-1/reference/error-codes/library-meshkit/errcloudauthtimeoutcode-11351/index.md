# ErrCloudAuthTimeoutCode-11351

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11351` (`ErrCloudAuthTimeoutCode-11351`)
- **Severity:** Alert

## Short description

Timed out obtaining cloud credentials for the managed Kubernetes cluster

## Probable cause

- The cloud provider's token or credentials endpoint (AWS STS, Google OAuth2, or an instance metadata server) is unreachable or not responding
- A network proxy or firewall is blocking or stalling requests from the Meshery process to the cloud provider

## Suggested remediation

- Verify that the Meshery host can reach the cloud provider's credential endpoints
- Retry the request; every new request starts a fresh attempt

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
