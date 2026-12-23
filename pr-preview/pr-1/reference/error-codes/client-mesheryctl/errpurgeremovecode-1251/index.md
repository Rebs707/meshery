# ErrPurgeRemoveCode-1251

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1251` (`ErrPurgeRemoveCode-1251`)
- **Severity:** Alert

## Probable cause

- Insufficient filesystem permissions
- The directory is in use by another process

## Suggested remediation

- Ensure sufficient permissions to delete the directory
- Retry the purge after closing any process using the directory

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
