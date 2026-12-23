# ErrReplaceTokenFileCode-1267

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1267` (`ErrReplaceTokenFileCode-1267`)
- **Severity:** Alert

## Short description

Failed to replace token file

## Probable cause

- The destination path may be locked by another process
- The filesystem may not support atomic rename

## Suggested remediation

- Retry the operation
- Run `mesheryctl system login` to re-authenticate

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
