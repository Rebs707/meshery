# ErrUndeployDesignCode-1005

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1005` (`ErrUndeployDesignCode-1005`)
- **Severity:** Alert

## Short description

Undeploying design failed

## Long description

Unable to undeploy design due to empty path

## Probable cause

- File path or design name not provided.

## Suggested remediation

- Provide a file path/design name.
- Usage: mesheryctl design undeploy -f [filepath]
- Example: mesheryctl design undeploy -f ./pattern.yml
- Description: Undeploy design

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
