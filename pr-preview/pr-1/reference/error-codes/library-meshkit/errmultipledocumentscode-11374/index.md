# ErrMultipleDocumentsCode-11374

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11374` (`ErrMultipleDocumentsCode-11374`)
- **Severity:** Alert

## Short description

Multiple YAML documents found in input

## Long description

Docker Compose files must be a single YAML document

## Probable cause

- Input contains multiple YAML documents separated by '---'
- This may be a Kubernetes manifest with multiple resources

## Suggested remediation

- Ensure the input is a single Docker Compose file
- If importing Kubernetes manifests, use the appropriate import method

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
