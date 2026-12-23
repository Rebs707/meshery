# ErrSignupProofOfWorkCode-1273

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1273` (`ErrSignupProofOfWorkCode-1273`)
- **Severity:** Alert

## Short description

Unable to solve the sign-up proof-of-work challenge

## Probable cause

- The challenge uses an algorithm this mesheryctl does not support, expired, or was cancelled

## Suggested remediation

- Run `mesheryctl system signup` again; if the algorithm is unsupported, upgrade mesheryctl

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
