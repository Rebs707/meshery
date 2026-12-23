# ErrUnsupportedPlatformCode-1067

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1067` (`ErrUnsupportedPlatformCode-1067`)
- **Severity:** Alert

## Short description

Unsupported platform

## Long description

The provided platform is not supported.

## Probable cause

- The platform is not supported for the deployment of Meshery

## Suggested remediation

- Supported platforms are:
- - docker
- - kubernetes
- Verify this setting in your meshconfig or by running `mesheryctl system context view`

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
