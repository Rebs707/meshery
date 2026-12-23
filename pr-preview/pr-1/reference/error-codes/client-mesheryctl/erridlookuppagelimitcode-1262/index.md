# ErrIDLookupPageLimitCode-1262

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1262` (`ErrIDLookupPageLimitCode-1262`)
- **Severity:** Alert

## Short description

ID lookup hit page limit

## Probable cause

- The server did not report a total count and every page was full, so mesheryctl stopped at the page limit without confirming the list is complete.

## Suggested remediation

- Provide the full ID instead of a short prefix, or retry the command.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
