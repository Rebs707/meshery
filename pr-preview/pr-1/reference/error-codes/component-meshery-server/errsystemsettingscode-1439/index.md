# ErrSystemSettingsCode-1439

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1439` (`ErrSystemSettingsCode-1439`)
- **Severity:** Alert

## Short description

Error accessing server-wide system settings

## Probable cause

- The system_settings store could not be read or written, or the stored value is not valid JSON.

## Suggested remediation

- Verify Meshery Server's database is reachable and writable, then retry the operation.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
