# ErrWriteRegistryLogsCode-1425

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1425` (`ErrWriteRegistryLogsCode-1425`)
- **Severity:** Alert

## Short description

Failed to flush registry logs

## Probable cause

- The path configured in REGISTRY_LOG_FILE is not writable by the Meshery process (missing directory, missing permissions, or the disk is full).
- An in-memory log entry could not be marshaled into the on-disk format.

## Suggested remediation

- Verify REGISTRY_LOG_FILE points to a writable path with sufficient free disk and that the Meshery process owns or has write permission to its parent directory.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
