# ErrSignupLocalProviderCode-1268

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1268` (`ErrSignupLocalProviderCode-1268`)
- **Severity:** Alert

## Short description

Provider does not support account sign-up

## Probable cause

- The Local provider does not have accounts
- The Meshery Server is pinned to the Local provider

## Suggested remediation

- Choose a remote provider with --provider (run `mesheryctl system provider list` to see options)
- Omit --provider to choose one interactively

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
