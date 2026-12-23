# ErrResetInProgressCode-1481

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1481` (`ErrResetInProgressCode-1481`)
- **Severity:** Alert

## Short description

A database reset is already in progress

## Long description

Seeding from a previous reset has not finished; starting another would drop tables mid-seed

## Probable cause

- A reset was requested while an earlier one was still seeding keys, catalog designs, or components

## Suggested remediation

- Wait for the in-flight reset to finish, then retry

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
