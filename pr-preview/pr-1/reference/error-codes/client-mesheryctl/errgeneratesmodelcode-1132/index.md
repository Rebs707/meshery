# ErrGeneratesModelCode-1132

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1132` (`ErrGeneratesModelCode-1132`)
- **Severity:** Alert

## Probable cause

- Registrant used for the model is not supported
- Verify the model's source URL.
- Failed to create a local directory in the filesystem for this model.

## Suggested remediation

- Ensure that each kind of registrant used is a supported kind.
- Ensure correct model source URL is provided and properly formatted.
- Ensure sufficient permissions to allow creation of model directory.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
