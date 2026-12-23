# ErrDiscoverNotSupportedCode-1019

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1019` (`ErrDiscoverNotSupportedCode-1019`)
- **Severity:** Alert

## Short description

Standalone discovery pass is not supported

## Probable cause

- The platform's watch mechanism performs the initial inventory itself

## Suggested remediation

- Call Watch instead of Discover

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
