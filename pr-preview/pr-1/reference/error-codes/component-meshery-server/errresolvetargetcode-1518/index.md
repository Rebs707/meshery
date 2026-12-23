# ErrResolveTargetCode-1518

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1518` (`ErrResolveTargetCode-1518`)
- **Severity:** Alert

## Short description

Failed to resolve console target

## Probable cause

- The cluster's API server is unreachable or timed out.
- The resource's owner is in a state the driver could not interpret.

## Suggested remediation

- Confirm the connection is connected and its cluster is reachable, then retry.
- Check the Meshery server logs for the underlying API error.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
