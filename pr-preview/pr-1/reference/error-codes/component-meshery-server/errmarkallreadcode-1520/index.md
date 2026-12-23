# ErrMarkAllReadCode-1520

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1520` (`ErrMarkAllReadCode-1520`)
- **Severity:** Alert

## Short description

Could not mark all notifications as read.

## Probable cause

- The database is unavailable.
- The remote provider is unreachable or rejected the request.
- The current provider does not support event persistence.

## Suggested remediation

- Retry the request.
- Verify the configured provider is reachable and supports event persistence.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
