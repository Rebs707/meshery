# ErrMigrateEventCorrelationIndexCode-1487

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1487` (`ErrMigrateEventCorrelationIndexCode-1487`)
- **Severity:** Alert

## Short description

Meshery Server could not create the index that keeps one open event per condition

## Probable cause

- The events table has more than one open event (no resolved_at) with the same owner and correlation_key, which an earlier Meshery Server could have recorded
- The database is read-only, locked by another process or not reachable

## Suggested remediation

- Resolve or delete the duplicate open events for that owner and correlation_key, then restart Meshery Server
- Make sure Meshery Server can write to its database, or perform a hard reset

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
