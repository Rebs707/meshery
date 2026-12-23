# ErrControllersConfigMetadataCode-1438

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1438` (`ErrControllersConfigMetadataCode-1438`)
- **Severity:** Alert

## Short description

Unable to read or write the connection's controllers configuration.

## Probable cause

- The controllers_config entry on the connection's metadata is not valid JSON or does not match the expected schema.

## Suggested remediation

- Clear the connection's controllers configuration override and reapply it from the Connections page.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
