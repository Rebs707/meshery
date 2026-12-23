# ErrExtensionProxyCode-1427

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1427` (`ErrExtensionProxyCode-1427`)
- **Severity:** Alert

## Short description

Extension proxy request failed

## Probable cause

- The remote provider could not be reached (network failure, DNS resolution, or TLS handshake failure).
- The remote provider returned a non-2xx response that the proxy could not translate.
- The active provider is the local provider, which has no extensions backend.

## Suggested remediation

- Verify the remote provider is reachable from this Meshery instance and that the user's session token has not expired. Retry the request after re-authenticating if the failure persists.
- If running against the local provider, switch to a remote provider that exposes the extensions surface.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
