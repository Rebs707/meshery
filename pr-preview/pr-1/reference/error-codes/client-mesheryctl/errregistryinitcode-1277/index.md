# ErrRegistryInitCode-1277

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1277` (`ErrRegistryInitCode-1277`)
- **Severity:** Alert

## Short description

Unable to scaffold the model source

## Probable cause

- An invalid model name, flag value or source URL was provided
- A model-source.yaml already exists for this model
- The target directory cannot be written

## Suggested remediation

- Check the model name and flag values against `mesheryctl registry init --help`
- Pass --force to overwrite an existing model-source.yaml
- Ensure the target directory is writable

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
