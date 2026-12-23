# ErrNoSystemEventSinkCode-1482

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1482` (`ErrNoSystemEventSinkCode-1482`)
- **Severity:** Alert

## Short description

No sink is configured for Meshery's system events

## Long description

HandlerConfig.SystemEventPersister is nil, so events raised outside a user request - registry seeding summaries and registration failures - cannot be persisted

## Probable cause

- Meshery Server was built with a HandlerConfig that does not wire SystemEventPersister

## Suggested remediation

- Set HandlerConfig.SystemEventPersister when constructing the handler configuration; on a released build this indicates a defect, so please report it at https://github.com/meshery/meshery/issues/new/choose

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
