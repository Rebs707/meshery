# ErrInvalidGitHubSourceURLCode-11140

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11140` (`ErrInvalidGitHubSourceURLCode-11140`)
- **Severity:** Alert

## Probable cause

- sourceURL provided might be invalid
- provided repo/version tag does not exist

## Suggested remediation

- ensure sourceURL follows the format: git://\<owner>/\<repositoryname>/\<branch>/\<version>/\<path from the root of repository>

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
