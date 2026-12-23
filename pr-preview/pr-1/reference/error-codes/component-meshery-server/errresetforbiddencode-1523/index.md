# ErrResetForbiddenCode-1523

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1523` (`ErrResetForbiddenCode-1523`)
- **Severity:** Alert

## Short description

Database reset is restricted to administrators

## Long description

Resetting the system database drops its tables and re-seeds it, so only a Provider Admin or an Org Admin may request it

## Probable cause

- The signed-in account does not hold a Provider Admin or Org Admin role in any organization

## Suggested remediation

- Ask a Provider Admin or Org Admin to reset the database, or sign in with an account that holds one of those roles

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
