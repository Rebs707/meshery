# ErrAmbiguousEnforcedProviderCode-1522

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1522` (`ErrAmbiguousEnforcedProviderCode-1522`)
- **Severity:** Fatal

## Short description

Configured PROVIDER names more than one registered provider

## Long description

Meshery Server refuses to start rather than pin one of the remote providers that publish the configured name

## Probable cause

- With PROVIDER_CAPABILITIES_FILEPATH set, every remote provider listed in PROVIDER_BASE_URLS loads that one file and publishes its providerName; without it, more than one listed remote provider publishes the same providerName

## Suggested remediation

- Set PROVIDER to the base URL of the one remote provider to pin, or list only that URL in PROVIDER_BASE_URLS

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
