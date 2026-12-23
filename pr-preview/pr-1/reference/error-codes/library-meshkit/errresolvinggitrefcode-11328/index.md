# ErrResolvingGitRefCode-11328

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11328` (`ErrResolvingGitRefCode-11328`)
- **Severity:** Alert

## Short description

Could not resolve the git reference to a commit

## Probable cause

- The reference does not exist on the remote repository
- The repository is private and no access token was supplied
- The GitHub API rate limit has been exhausted

## Suggested remediation

- Verify the branch, tag or reference name exists on the remote
- Supply a GitHub App or OAuth token with the Token option so private repositories and higher rate limits are available

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
