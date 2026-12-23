# ErrUnregisteredEnforcedProviderCode-1521

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1521` (`ErrUnregisteredEnforcedProviderCode-1521`)
- **Severity:** Fatal

## Short description

Configured PROVIDER names no registered provider

## Long description

Meshery Server refuses to start rather than fall back to the provider chooser, which would include the unauthenticated Local Provider

## Probable cause

- The value names no listed remote provider, or names a provider whose capabilities did not load at startup

## Suggested remediation

- Remote providers are registered only from PROVIDER_BASE_URLS: list the provider's URL there and set PROVIDER to that URL, which resolves without contacting the provider, or unset PROVIDER to use the provider chooser. A name the provider publishes, such as Meshery, resolves only if its capabilities load at startup, from the provider's capabilities probe or from PROVIDER_CAPABILITIES_FILEPATH when that is set.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
