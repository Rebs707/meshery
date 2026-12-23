# ErrInvalidExtensionProxyPathCode-1490

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1490` (`ErrInvalidExtensionProxyPathCode-1490`)
- **Severity:** Alert

## Short description

Invalid extension proxy path

## Probable cause

- The path does not start with '/api/extensions' or has an invalid delimiter
- The URL format might be malformed or manipulated

## Suggested remediation

- Ensure the request path starts with '/api/extensions' followed by a valid subpath (e.g. '/api/extensions/users')
- Check client routing and extension configuration

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
