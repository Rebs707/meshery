# ErrFetchingGitBlobCode-11330

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11330` (`ErrFetchingGitBlobCode-11330`)
- **Severity:** Alert

## Short description

Could not fetch the contents of a file in the repository

## Probable cause

- The blob was removed after the tree was listed
- The repository is private and no access token was supplied
- The GitHub API rate limit has been exhausted

## Suggested remediation

- Retry the import so a fresh tree is listed
- Supply a GitHub App or OAuth token with the Token option so private repositories and higher rate limits are available

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
