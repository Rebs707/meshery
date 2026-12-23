# ErrDiscoverActionCode-1503

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1503` (`ErrDiscoverActionCode-1503`)
- **Severity:** Critical

## Short description

Error discover action

## Probable cause

- Failed to perform discover action for the kubernetes machine

## Suggested remediation

- Check if provider is passed to machine from golang context correctly
- Check if connection data is available for this kubernetes machine

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
