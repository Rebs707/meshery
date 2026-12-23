# ErrPurgeUnsafePathCode-1252

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1252` (`ErrPurgeUnsafePathCode-1252`)
- **Severity:** Alert

## Probable cause

- A model version directory name escapes the models directory
- The models directory layout was modified while the purge was running

## Suggested remediation

- Inspect the models directory for unexpected entries
- Re-run mesheryctl registry purge from the root of a meshery/meshery fork

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
