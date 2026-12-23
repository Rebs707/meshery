# ErrConsoleForbiddenCode-1516

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1516` (`ErrConsoleForbiddenCode-1516`)
- **Severity:** Alert

## Short description

Not authorized to open this console

## Probable cause

- The connection's credentials lack the RBAC permission this console requires: `pods/exec` (create) for a terminal, `pods/log` (get) for logs, and `get` on the addressed resource.
- The connection's token has expired or been revoked.

## Suggested remediation

- Grant the connection's identity the missing permission, e.g. with a Role and RoleBinding in the target namespace.
- Re-register the connection with credentials that are currently valid.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
