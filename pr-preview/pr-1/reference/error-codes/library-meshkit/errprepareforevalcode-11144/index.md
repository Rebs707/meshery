# ErrPrepareForEvalCode-11144

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11144` (`ErrPrepareForEvalCode-11144`)
- **Severity:** Alert

## Short description

error preparing for evaluation

## Probable cause

- query might be empty
- rego store provided without associated transaction
- uncommitted transaction

## Suggested remediation

- please provide the transaction for the loaded store

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
