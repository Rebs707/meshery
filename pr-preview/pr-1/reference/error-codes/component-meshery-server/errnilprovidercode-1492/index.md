# ErrNilProviderCode-1492

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1492` (`ErrNilProviderCode-1492`)
- **Severity:** Alert

## Short description

Provider not initialized

## Long description

Provider instance passed to the handler is nil

## Probable cause

- The handler was invoked without an initialized provider instance

## Suggested remediation

- Ensure the provider is properly initialized before handling the request

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
