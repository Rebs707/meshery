# ErrSlowConsumerCode-1515

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1515` (`ErrSlowConsumerCode-1515`)
- **Severity:** None

## Short description

Console closed because the client stopped reading

## Long description

Output from the console backed up beyond the server's outbound buffer because the client did not read it, so the console was terminated.

## Probable cause

- The browser tab holding the console was suspended or throttled.
- The network path to the client stalled.
- The console produced output faster than the client could consume it.

## Suggested remediation

- Reopen the console.
- If the target emits a very high volume of output, narrow the log stream with a tail limit or a time bound.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
