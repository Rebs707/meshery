# ErrProviderAmbiguousCode-1260

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1260` (`ErrProviderAmbiguousCode-1260`)
- **Severity:** Alert

## Short description

More than one provider matches that name

## Probable cause

- Two or more providers share the same display name

## Suggested remediation

- Run `mesheryctl system provider list` to see the registration keys
- Pass a registration key to --provider instead of the display name

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
