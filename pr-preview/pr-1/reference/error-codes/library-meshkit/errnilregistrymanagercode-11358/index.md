# ErrNilRegistryManagerCode-11358

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11358` (`ErrNilRegistryManagerCode-11358`)
- **Severity:** Alert

## Short description

registry manager is not initialized

## Long description

nil RegistryManager passed to NewRegoInstance

## Probable cause

- caller did not initialize RegistryManager before creating Rego instance

## Suggested remediation

- initialize a valid RegistryManager and pass it to NewRegoInstance

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
