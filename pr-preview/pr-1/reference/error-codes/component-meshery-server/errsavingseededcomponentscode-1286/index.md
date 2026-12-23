# ErrSavingSeededComponentsCode-1286

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1286` (`ErrSavingSeededComponentsCode-1286`)
- **Severity:** Alert

## Short description

Error while saving sample

## Probable cause

- User doesn't have permission to save content.
- Database unreachable.
- Database locked or corrupt.
- Content unsupported.

## Suggested remediation

- Retry fetching content
- Retry sigining in
- Login with correct user account
- Retry after deleting '~/.meshery/config'.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
