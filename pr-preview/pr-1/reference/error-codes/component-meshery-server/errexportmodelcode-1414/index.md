# ErrExportModelCode-1414

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1414` (`ErrExportModelCode-1414`)
- **Severity:** Alert

## Probable cause

- Temp directory is not writable.
- Model definition references a missing dependency.
- OCI/tar tooling produced an invalid artifact.

## Suggested remediation

- Retry the export; if it persists, inspect server logs and disk availability under the temp directory.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
