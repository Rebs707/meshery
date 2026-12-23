# ErrUnsafeKubeCredentialCode-1500

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1500` (`ErrUnsafeKubeCredentialCode-1500`)
- **Severity:** Alert

## Short description

The Kubernetes credential is not allowed to run commands or read files on the Meshery Server host

## Probable cause

- exec plugins, auth-providers and certificate, key or token file paths are executed or read on the machine running Meshery Server, so only the server's own kubeconfig may use them

## Suggested remediation

- Replace the credential with embedded data (client-certificate-data, client-key-data, certificate-authority-data, token) and save it again

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
