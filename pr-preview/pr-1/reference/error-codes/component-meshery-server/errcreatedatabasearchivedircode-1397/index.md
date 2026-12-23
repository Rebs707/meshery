# ErrCreateDatabaseArchiveDirCode-1397

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1397` (`ErrCreateDatabaseArchiveDirCode-1397`)
- **Severity:** Alert

## Short description

Directory could not be created due to a non-existent path

## Probable cause

- Meshery's configuration directory does not exist or is not writable

## Suggested remediation

- Verify that ~/.meshery/config exists and that the server process has write permission

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
