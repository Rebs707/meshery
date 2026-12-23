# ErrDirPkgUnitParseFailCode-11267

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11267` (`ErrDirPkgUnitParseFailCode-11267`)
- **Severity:** Alert

## Probable cause

- The directory might not have a valid model definition
- Might be some internal issues while walking the file tree

## Suggested remediation

- Make sure that there is a valid model definition present in the directory. Meshery's registration pipeline currently does not support nested models, therefore the behaviour might be unexpected if it contains nested models.
- If there is an internal error, please try again after some time

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
