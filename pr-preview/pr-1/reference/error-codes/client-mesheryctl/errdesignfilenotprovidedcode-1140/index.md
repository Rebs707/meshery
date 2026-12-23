# ErrDesignFileNotProvidedCode-1140

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1140` (`ErrDesignFileNotProvidedCode-1140`)
- **Severity:** Alert

## Short description

Design file path not provided

## Long description

Design [File | File Path | URL] isn't specified

## Probable cause

- [File | File Path | URL] not detected. The '-f' flag is missing or empty in the 'mesheryctl design import' command

## Suggested remediation

- Provide the path to the design file using the '-f' flag. Ensure that the file path or URL is correctly specified and accessible.
- Usage: mesheryctl design import -f [file/url]
- Example: mesheryctl design import -f ./pattern.yml

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
