# ErrUnsupportedConsoleCode-1508

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1508` (`ErrUnsupportedConsoleCode-1508`)
- **Severity:** Alert

## Short description

Console kind is not supported for this target

## Probable cause

- The resource type does not support this console kind.
- The resource is not in a state that admits this console kind, e.g. a pod that is not running.

## Suggested remediation

- Request a console kind the target supports; query the capabilities endpoint for the target to discover which kinds are available.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
