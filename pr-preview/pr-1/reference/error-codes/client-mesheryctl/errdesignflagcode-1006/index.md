# ErrDesignFlagCode-1006

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1006` (`ErrDesignFlagCode-1006`)
- **Severity:** Alert

## Short description

Invalid command

## Long description

Wrong use of command flags

## Probable cause

- -a/all flag is being used while an design is specified

## Suggested remediation

- -a/-all cannot be used when [design name|id] is specified

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
