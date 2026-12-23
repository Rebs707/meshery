# ErrHandlerPanicCode-1495

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1495` (`ErrHandlerPanicCode-1495`)
- **Severity:** Alert

## Short description

Meshery Server hit an unexpected internal error while handling the request

## Long description

The handler for this request panicked. The panic value and stack are recorded in the server log, not in this response

## Probable cause

- A defect in Meshery Server caused the handler for this request to panic

## Suggested remediation

- Retry the request
- If it keeps failing, report it at https://github.com/meshery/meshery/issues/new/choose together with the request that triggered it; the server log holds the full stack

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
