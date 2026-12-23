# ErrFetchTokenCode-1386

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1386` (`ErrFetchTokenCode-1386`)
- **Severity:** Alert

## Short description

Failed to obtain authentication token from request context

## Probable cause

- The request may not be authenticated or the token was not propagated into the context

## Suggested remediation

- Ensure the request is authenticated and that upstream middleware injects the token into context

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
