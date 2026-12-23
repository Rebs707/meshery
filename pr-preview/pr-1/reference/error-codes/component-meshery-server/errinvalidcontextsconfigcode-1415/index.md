# ErrInvalidContextsConfigCode-1415

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1415` (`ErrInvalidContextsConfigCode-1415`)
- **Severity:** Alert

## Short description

Invalid contexts configuration

## Probable cause

- The `contexts` form field is not a valid JSON map from context ID to {meshsync_deployment_mode: string}.

## Suggested remediation

- Send a well-formed JSON object in the `contexts` form field, e.g. {"\<contextID>": {"meshsync_deployment_mode": "operator"}}.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
