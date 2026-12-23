# ErrProviderNotFoundCode-1259

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1259` (`ErrProviderNotFoundCode-1259`)
- **Severity:** Alert

## Short description

Requested provider is not available on this Meshery Server

## Probable cause

- The provider name is misspelled
- The Meshery Server is pinned to a different provider

## Suggested remediation

- Run `mesheryctl system provider list` to see the providers this server offers
- Omit --provider to choose one interactively

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
