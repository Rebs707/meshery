# ErrHandlerGenerateUUIDCode-1407

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1407` (`ErrHandlerGenerateUUIDCode-1407`)
- **Severity:** Alert

## Short description

Failed to generate a unique identifier

## Probable cause

- Secure random source is unavailable on this host

## Suggested remediation

- Retry the request; if the error persists, verify the host's /dev/urandom or equivalent entropy source is accessible

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
