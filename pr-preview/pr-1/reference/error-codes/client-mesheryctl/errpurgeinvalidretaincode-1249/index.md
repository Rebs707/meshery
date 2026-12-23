# ErrPurgeInvalidRetainCode-1249

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1249` (`ErrPurgeInvalidRetainCode-1249`)
- **Severity:** Alert

## Long description

--retain must be a positive integer, but a value less than 1 was provided

## Probable cause

- A value less than 1 was passed to the --retain flag

## Suggested remediation

- Pass --retain with a value of 1 or greater

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
