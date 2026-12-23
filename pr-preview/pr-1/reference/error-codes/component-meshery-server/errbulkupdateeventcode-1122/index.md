# ErrBulkUpdateEventCode-1122

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1122` (`ErrBulkUpdateEventCode-1122`)
- **Severity:** Alert

## Short description

Could not update status for one or more events.

## Probable cause

- Event has been deleted or does not exist.
- The requested event status is invalid.
- Meshery Database is corrupt.

## Suggested remediation

- Verify that the event still exists.
- Verify that the requested event status is supported.
- Visit Settings and reset the Meshery database.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
