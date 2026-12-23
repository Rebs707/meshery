# ErrInvalidTargetCode-1510

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1510` (`ErrInvalidTargetCode-1510`)
- **Severity:** Alert

## Short description

Invalid console target

## Probable cause

- A required query parameter such as `resource` or `name` was omitted.
- A URL template did not get its parameter substituted.

## Suggested remediation

- Supply `resource` and `name` (and `namespace` for namespaced resources) as query parameters on the console request.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
