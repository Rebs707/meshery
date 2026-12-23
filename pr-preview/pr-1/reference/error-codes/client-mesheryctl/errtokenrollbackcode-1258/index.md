# ErrTokenRollbackCode-1258

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1258` (`ErrTokenRollbackCode-1258`)
- **Severity:** Fatal

## Short description

Unable to assign token or roll back created token

## Probable cause

- Assigning the token to the target context failed, and deleting the newly created token during rollback also failed.

## Suggested remediation

- Remove the orphaned token from meshconfig or run `mesheryctl system token delete <token-name>`, and verify the target context exists with `mesheryctl system context view`.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
