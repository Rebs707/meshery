# ErrBulkDeleteEventCode-1123

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1123` (`ErrBulkDeleteEventCode-1123`)
- **Severity:** Alert

## Short description

Could not delete one or more events.

## Probable cause

- Event has been deleted or does not exist.
- Meshery Database is corrupt.

## Suggested remediation

- Confirm that the status you are using is valid and a supported event status. Refer to Meshery Docs for a list of event statuses. Check for availability of a new version of Meshery Server. Try upgrading to the latest version.
- Visit Settings and reset the Meshery database.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
