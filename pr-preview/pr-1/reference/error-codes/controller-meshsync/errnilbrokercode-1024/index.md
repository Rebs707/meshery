# ErrNilBrokerCode-1024

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1024` (`ErrNilBrokerCode-1024`)
- **Severity:** Alert

## Short description

Broker handler is nil

## Long description

Handler has no active broker handler initialized

## Probable cause

- Handler was invoked with an uninitialized or nil Broker handler

## Suggested remediation

- Supply a valid broker.Handler to meshsync.New

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
