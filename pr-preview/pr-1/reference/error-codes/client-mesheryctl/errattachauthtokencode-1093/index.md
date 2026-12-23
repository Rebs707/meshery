# ErrAttachAuthTokenCode-1093

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1093` (`ErrAttachAuthTokenCode-1093`)
- **Severity:** Alert

## Short description

Authentication token Not Found

## Probable cause

- The user is not logged in to generate a token.

## Suggested remediation

- Log in with `mesheryctl system login` or supply a valid user token using the --token (or -t) flag.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
