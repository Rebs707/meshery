# ErrParseK8sManifestCode-1315

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1315` (`ErrParseK8sManifestCode-1315`)
- **Severity:** Alert

## Short description

Failed to parse manifest into JSON

## Probable cause

- Ensure manifests are valid and also use the restricted YAML features like using only "strings" in the field names

## Suggested remediation

- Ensure YAML is a valid Kubernetes Manifest

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
