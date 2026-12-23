# ErrUpdateConnectionCode-1413

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1413` (`ErrUpdateConnectionCode-1413`)
- **Severity:** Alert

## Short description

Could not update the connection

## Probable cause

- Remote provider is unreachable.
- Connection has been deleted since it was loaded.
- Persisted metadata is corrupt.

## Suggested remediation

- Verify provider connectivity and that the connection still exists, then retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
