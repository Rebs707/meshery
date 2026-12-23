# ErrSeekFailedCode-11263

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11263` (`ErrSeekFailedCode-11263`)
- **Severity:** Alert

## Short description

Unable to reset the position within the OCI data.

## Probable cause

- The function attempted to move to the start of the data but failed. This could happen if the data is corrupted or not in the expected format.

## Suggested remediation

- Ensure the input data is a valid OCI archive and try again. Check if the data is compressed correctly and is not corrupted.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
