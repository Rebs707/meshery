# ErrVerifyTokenFileACLCode-1283

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1283` (`ErrVerifyTokenFileACLCode-1283`)
- **Severity:** Alert

## Short description

Failed to verify token file ACL restrictions

## Probable cause

- The token file access control list may have been modified by another process
- The token file may inherit insecure permissions from its parent directory

## Suggested remediation

- Retry the operation
- Ensure the directory containing the token file is secure
- Run `mesheryctl system login` to re-authenticate

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
