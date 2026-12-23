# ErrRedirectChangesMethodCode-1263

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1263` (`ErrRedirectChangesMethodCode-1263`)
- **Severity:** Alert

## Short description

Redirect would change the request method

## Probable cause

- The current context's endpoint is not the address Meshery Server answers on directly (for example an http:// endpoint behind a proxy that redirects to https), or the request path is not in the form the server routes (for example it contains a doubled slash)

## Suggested remediation

- Set the current context's endpoint to the Meshery server base URL (scheme, host, and port), not the redirected resource path; check it with `mesheryctl system context view`

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
