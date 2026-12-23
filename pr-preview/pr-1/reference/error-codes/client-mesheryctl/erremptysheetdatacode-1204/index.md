# ErrEmptySheetDataCode-1204

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1204` (`ErrEmptySheetDataCode-1204`)
- **Severity:** Alert

## Short description

Invalid or empty spreadsheet provided

## Probable cause

- The spreadsheet must contain valid relationship entries with the required headers.

## Suggested remediation

- Ensure the spreadsheet contains at least two headers and corresponding values for it's headers. Refer to the Meshery relationship csv for the expected spreadsheet format "https://github.com/meshery/meshery/blob/master/mesheryctl/templates/template-csvs/Relationships.csv"

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
