# ErrInvalidRequestDataCode-1035

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1035` (`ErrInvalidRequestDataCode-1035`)
- **Severity:** Alert

## Short description

Invalid pipeline request data

## Probable cause

- Previous pipeline stage produced an unexpected data type

## Suggested remediation

- Ensure upstream pipeline steps pass a map[string]cache.Store in Request.Data

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
