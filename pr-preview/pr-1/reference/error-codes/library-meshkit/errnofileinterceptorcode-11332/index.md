# ErrNoFileInterceptorCode-11332

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11332` (`ErrNoFileInterceptorCode-11332`)
- **Severity:** Alert

## Short description

No file interceptor is registered to receive the fetched files

## Long description

Fetching hands every file it downloads to a registered file interceptor, and the walker has none

## Probable cause

- RegisterFileInterceptor was not called on the walker before the files were fetched

## Suggested remediation

- Call RegisterFileInterceptor with the function that should receive each fetched file

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
