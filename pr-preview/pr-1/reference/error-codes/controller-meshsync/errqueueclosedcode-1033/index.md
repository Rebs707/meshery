# ErrQueueClosedCode-1033

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1033` (`ErrQueueClosedCode-1033`)
- **Severity:** Alert

## Short description

Output work queue is shut down

## Long description

Write was called on a QueuingWriter after Shutdown

## Probable cause

- Discovery event arrived while or after the output queue was shutting down

## Suggested remediation

- Ensure informers stop emitting before or concurrently with queue shutdown

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
