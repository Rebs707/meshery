# ErrMigrateEventIndexesCode-1491

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1491` (`ErrMigrateEventIndexesCode-1491`)
- **Severity:** Alert

## Short description

Meshery Server could not create the indexes the Notification Center queries use

## Probable cause

- The database is read-only, locked by another process or not reachable

## Suggested remediation

- Make sure Meshery Server can write to its database, then restart Meshery Server

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
