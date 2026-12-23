# ErrSeedingComponentsCode-1358

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1358` (`ErrSeedingComponentsCode-1358`)
- **Severity:** Alert

## Short description

Failed to register the given models into meshery's registry

## Probable cause

- Given models may not be in accordance with Meshery's schema
- Internal(OS level) error while reading files

## Suggested remediation

- Make sure the models being seeded are valid in accordance with Meshery's schema
- If it is an internal error, please try again after some time

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
