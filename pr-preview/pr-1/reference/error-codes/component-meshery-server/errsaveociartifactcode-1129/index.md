# ErrSaveOCIArtifactCode-1129

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1129` (`ErrSaveOCIArtifactCode-1129`)
- **Severity:** Alert

## Short description

Failed to persist OCI artifact

## Probable cause

- unable to read source directory
- source directory is corrupted
- unable to persist in requested location
- OCI img may be corrupted

## Suggested remediation

- check if the source directory is valid and has sufficient permissions
- check if the source directory is not corrupted
- check if sufficient permissions are available to write in requested location
- check if the OCI img is not corrupted

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
