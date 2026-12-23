# ErrAssignTokenCode-1257

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1257` (`ErrAssignTokenCode-1257`)
- **Severity:** Fatal

## Short description

Unable to assign token to context

## Probable cause

- The token or the target context may not exist in meshconfig, or meshconfig could not be read or written.

## Suggested remediation

- Verify the token exists with `mesheryctl system token list` (create it with `mesheryctl system token create <token-name>`), verify the target context exists with `mesheryctl system context view`, and ensure your meshconfig file is accessible.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
