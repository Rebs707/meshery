# ErrOpenConsoleCode-1511

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1511` (`ErrOpenConsoleCode-1511`)
- **Severity:** Alert

## Probable cause

- The remote API server rejected the streaming upgrade.
- The connection's credentials lack the RBAC permission the console requires, e.g. `pods/exec` or `pods/log`.
- The target became unreachable while the console was being established.

## Suggested remediation

- Confirm the cluster is reachable and that the connection's credentials are authorized for the subresource this console uses.
- Check the Meshery server logs for the underlying transport error.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
