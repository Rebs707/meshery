# ErrUnreachableKubeAPICode-1304

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1304` (`ErrUnreachableKubeAPICode-1304`)
- **Severity:** Alert

## Short description

Error communicating with the Kubernetes API server.

## Long description

Meshery Server did not get an answer from the cluster's API server.

## Probable causes

Each cause lists the remediations that address it.

### The Kubernetes API server is not reachable.

- Verify network connectivity and Kubernetes API responsiveness between Meshery Server and your cluster.
- Once the cause is fixed, reconnect the cluster's connection from Connections, or wait for Meshery Server to discover it again.

### Credentials are invalid.

- Ensure client credential is not expired and is properly formed.
- Once the cause is fixed, reconnect the cluster's connection from Connections, or wait for Meshery Server to discover it again.

### The cluster's serving certificate is not trusted by Meshery Server.

- Remove the cluster credential and enable 'insecure-skip-tls-verify'.
- Once the cause is fixed, reconnect the cluster's connection from Connections, or wait for Meshery Server to discover it again.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
