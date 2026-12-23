# ErrNilClientCode-1016

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1016` (`ErrNilClientCode-1016`)
- **Severity:** Alert

## Short description

Kubernetes client is nil

## Long description

Handler has no active kubernetes client initialized

## Probable cause

- Handler was invoked with an uninitialized or nil Kubernetes client

## Suggested remediation

- Supply a valid Kubernetes client to meshsync.New

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
