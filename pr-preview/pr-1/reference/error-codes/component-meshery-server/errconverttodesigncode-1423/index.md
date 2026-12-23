# ErrConvertToDesignCode-1423

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1423` (`ErrConvertToDesignCode-1423`)
- **Severity:** Alert

## Short description

Failed to convert uploaded file to a design

## Probable cause

- The uploaded file extension is not one of the supported import formats (.yml, .yaml, .json, .tar, .tar.gz, .tgz, .zip).
- The file is corrupt or its content does not parse as the type implied by its extension.
- The Kubernetes manifest references a kind/apiVersion that does not match any registered component definition.

## Suggested remediation

- Verify the file is one of the supported formats and content-types, and that it parses cleanly outside Meshery.
- If the source is a Kubernetes manifest, ensure each kind it references has a corresponding model registered in the Meshery registry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
