# ErrModelBuildImageCode-1287

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1287` (`ErrModelBuildImageCode-1287`)
- **Severity:** Fatal

## Short description

Unable to build the model image

## Probable cause

- The model files could not be packaged into an image layer

## Suggested remediation

- Check that the model files are readable and that the temporary directory (TMPDIR) is writable and has free disk space

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
