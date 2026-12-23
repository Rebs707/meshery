# ErrInvalidEventIDCode-1525

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1525` (`ErrInvalidEventIDCode-1525`)
- **Severity:** Alert

## Short description

Invalid event ID

## Long description

An event ID must be a UUID other than the nil UUID

## Probable cause

- The provided event ID is not a valid UUID
- The provided event ID is the nil UUID

## Suggested remediation

- Pass the ID of an existing event

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
