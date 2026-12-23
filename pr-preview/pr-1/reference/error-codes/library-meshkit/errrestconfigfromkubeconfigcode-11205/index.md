# ErrRestConfigFromKubeConfigCode-11205

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11205` (`ErrRestConfigFromKubeConfigCode-11205`)
- **Severity:** Alert

## Short description

Failed to create REST config from kubeconfig.

## Probable cause

- The provided kubeconfig data might be invalid or corrupted.
- The kubeconfig might be incomplete or missing required fields.

## Suggested remediation

- Verify that the kubeconfig data is valid.
- Ensure the kubeconfig contains all necessary cluster, user, and context information.
- Check if the kubeconfig data was properly read and passed to the function.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
