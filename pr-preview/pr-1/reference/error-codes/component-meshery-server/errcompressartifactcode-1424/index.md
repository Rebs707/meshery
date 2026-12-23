# ErrCompressArtifactCode-1424

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1424` (`ErrCompressArtifactCode-1424`)
- **Severity:** Alert

## Short description

Failed to compress design as OCI artifact

## Probable cause

- The server-side tar writer hit an I/O error while packaging the design YAML and the artifacthub-pkg metadata.
- Available memory or disk for the in-memory archive buffer was exhausted.

## Suggested remediation

- Retry the export. If the failure persists, inspect server logs for the underlying writer error and ensure the host has sufficient resources.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
