# ErrSendMachineEventCode-1429

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1429` (`ErrSendMachineEventCode-1429`)
- **Severity:** Alert

## Short description

Failed to advance connection state machine

## Probable cause

- The requested event is not valid from the connection's current state.
- A side-effect action attached to the transition (e.g. provisioning, discovery) returned an error.

## Suggested remediation

- Inspect the connection's current status before retrying. If the failure originates from a side-effect action, address the underlying cause (e.g. cluster reachability, credential validity) and retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
