# ErrGettingLatestReleaseTagCode-11173

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11173` (`ErrGettingLatestReleaseTagCode-11173`)
- **Severity:** Alert

## Short description

Could not fetch latest stable release from github

## Probable cause

- Failed to make GET request to github
- Invalid response received on github.com/\<org>/\<repo>/releases/stable

## Suggested remediation

- Make sure Github is reachable
- Make sure a valid response is available on github.com/\<org>/\<repo>/releases/stable

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
