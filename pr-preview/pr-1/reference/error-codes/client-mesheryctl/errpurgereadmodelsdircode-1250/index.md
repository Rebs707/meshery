# ErrPurgeReadModelsDirCode-1250

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1250` (`ErrPurgeReadModelsDirCode-1250`)
- **Severity:** Alert

## Probable cause

- The ./models directory is not readable
- Insufficient filesystem permissions

## Suggested remediation

- Ensure ./models exists and is readable
- Run mesheryctl registry purge from the root of a meshery/meshery fork

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
