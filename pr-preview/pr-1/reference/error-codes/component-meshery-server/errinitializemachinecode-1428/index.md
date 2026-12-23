# ErrInitializeMachineCode-1428

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1428` (`ErrInitializeMachineCode-1428`)
- **Severity:** Alert

## Short description

Failed to initialize connection state machine

## Probable cause

- The connection kind has no registered machine type in the state-machine registry.
- The state machine's persister could not write the initial state to the database.

## Suggested remediation

- Verify the connection kind is one of the supported types. If it is, retry the request and inspect server logs for the underlying machine-bootstrap error.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
