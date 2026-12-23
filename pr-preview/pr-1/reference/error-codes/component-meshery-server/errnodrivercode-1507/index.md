# ErrNoDriverCode-1507

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1507` (`ErrNoDriverCode-1507`)
- **Severity:** Alert

## Short description

Consoles are not supported for this connection kind

## Probable cause

- The connection's kind does not implement terminal or log console.
- A driver for this kind exists but was not registered at startup.

## Suggested remediation

- Open the console against a connection whose kind supports consoles, e.g. a Kubernetes connection.
- If this kind should support consoles, register its driver with the consoles registry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
