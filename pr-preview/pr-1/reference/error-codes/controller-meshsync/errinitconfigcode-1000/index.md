# ErrInitConfigCode-1000

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1000` (`ErrInitConfigCode-1000`)
- **Severity:** Alert

## Short description

Error while initializing MeshSync configuration

## Probable cause

- MeshSync custom resource is missing, uses an outdated schema, or has an invalid watch-list

## Suggested remediation

- Confirm that the meshsyncs.meshery.io CRD and meshery-meshsync custom resource are up to date and have a valid spec.watch-list

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
