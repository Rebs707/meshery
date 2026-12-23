# ErrSignupTerminalRequiredCode-1275

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1275` (`ErrSignupTerminalRequiredCode-1275`)
- **Severity:** Alert

## Short description

Sign-up needs an interactive terminal

## Long description

The password and the emailed verification code are read from the terminal, and none is attached.

## Probable cause

- mesheryctl is running in a script, a pipeline or with redirected input

## Suggested remediation

- Run `mesheryctl system signup` from an interactive terminal

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
