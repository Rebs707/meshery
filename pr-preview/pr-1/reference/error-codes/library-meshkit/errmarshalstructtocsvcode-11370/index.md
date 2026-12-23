# ErrMarshalStructToCSVCode-11370

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11370` (`ErrMarshalStructToCSVCode-11370`)
- **Severity:** Alert

## Short description

Failed to marshal struct to csv

## Probable cause

- The column names in your spreadsheet do not match the names in the struct.
- For example, the spreadsheet has a column named 'First Name' but the struct expects a column named 'firstname'. Please make sure the names match exactly.

## Suggested remediation

- The column names in the spreadsheet do not match the names in the struct. Please make sure they are spelled exactly the same and use the same case (uppercase/lowercase).
- The value you are trying to convert is not of the expected type for the column. Please ensure it is a [number, string, date, etc.].
- The column names in your spreadsheet do not match the names in the struct. For example, the spreadsheet has a column named 'First Name' but the struct expects a column named 'firstname'. Please make sure the names match exactly.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
