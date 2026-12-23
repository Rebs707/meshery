# ErrInvalidBaseURLCode-11331

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11331` (`ErrInvalidBaseURLCode-11331`)
- **Severity:** Alert

## Short description

Could not use the repository base URL for the GitHub API

## Probable cause

- The base URL passed to the walker is not a valid URL
- The base URL names a host other than github.com, which the Git Trees API cannot answer for

## Suggested remediation

- Pass a valid base URL such as https://github.com to the BaseURL option
- Walk a repository hosted elsewhere with Walk or WalkContext, which clone it with go-git

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
