# ErrDriverInitCode-1514

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1514` (`ErrDriverInitCode-1514`)
- **Severity:** Alert

## Short description

Failed to initialize the console driver

## Probable cause

- The connection has no credential associated with it.
- The stored credential is malformed or has been revoked.
- The remote provider could not be reached to fetch the credential.

## Suggested remediation

- Re-register the connection so a fresh credential is stored.
- Verify the connection is in a connected state before opening a console against it.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
