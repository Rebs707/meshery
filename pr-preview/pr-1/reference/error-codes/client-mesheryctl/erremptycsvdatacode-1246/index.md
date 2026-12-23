# ErrEmptyCSVDataCode-1246

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1246` (`ErrEmptyCSVDataCode-1246`)
- **Severity:** Alert

## Short description

Invalid or empty CSV file provided

## Probable cause

- The CSV file must contain valid relationship entries with the required headers.

## Suggested remediation

- Ensure the CSV file contains two header rows and at least one data row with a minimum of 15 columns. Refer to the Meshery relationship CSV template: "https://github.com/meshery/meshery/blob/master/mesheryctl/templates/template-csvs/Relationships.csv"

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
