# ErrDesignManifestCode-1007

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1007` (`ErrDesignManifestCode-1007`)
- **Severity:** Alert

## Short description

No file path detected

## Long description

No manifest file path detected

## Probable cause

- Manifest path not provided

## Suggested remediation

- Provide the path to the design manifest.
- Usage: mesheryctl design import -f [file/url]
- Example: mesheryctl design import -f ./pattern.yml

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
