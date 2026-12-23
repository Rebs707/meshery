# ErrConvertToByteCode-11372

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11372` (`ErrConvertToByteCode-11372`)
- **Severity:** Alert

## Probable cause

- Unsupported data types
- invalid configuration data
- failed serialization of data

## Suggested remediation

- check for any custom types in the data that might not be serializable
- Verify that the data type being passed is valid for conversion to []byte

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
