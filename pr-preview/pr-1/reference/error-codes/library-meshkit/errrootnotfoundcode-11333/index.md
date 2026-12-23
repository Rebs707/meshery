# ErrRootNotFoundCode-11333

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11333` (`ErrRootNotFoundCode-11333`)
- **Severity:** Alert

## Short description

Could not find the configured root path in the repository

## Probable cause

- The directory or file was renamed or removed on the reference being walked
- The root belongs to a different branch, tag or reference than the one configured

## Suggested remediation

- Verify the root path exists on the reference being walked
- Walk the repository with no root configured to read every file it holds

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
