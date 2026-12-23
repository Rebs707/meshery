# ErrNilConfigCode-1030

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1030` (`ErrNilConfigCode-1030`)
- **Severity:** Alert

## Short description

Config handler is nil

## Long description

Handler has no active config handler initialized

## Probable cause

- Handler was invoked with an uninitialized or nil Config handler

## Suggested remediation

- Supply a valid config.Handler to meshsync.New

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
