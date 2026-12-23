# ErrAcquireTokenFileLockCode-1266

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1266` (`ErrAcquireTokenFileLockCode-1266`)
- **Severity:** Alert

## Short description

Failed to acquire token file lock

## Probable cause

- Another process may be holding the token file lock longer than expected
- The named mutex may be inaccessible

## Suggested remediation

- Retry the operation
- Run `mesheryctl system login` to re-authenticate

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
