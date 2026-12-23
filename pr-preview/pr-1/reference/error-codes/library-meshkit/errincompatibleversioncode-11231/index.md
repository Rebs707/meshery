# ErrIncompatibleVersionCode-11231

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11231` (`ErrIncompatibleVersionCode-11231`)
- **Severity:** Alert

## Short description

This version of docker compose file is not compatible.

## Long description

This docker compose file is invalid since it's version is incompatible.

## Probable cause

- docker compose file with version greater than 3.3 is probably being used

## Suggested remediation

- Make sure that the compose file has version less than or equal to 3.3,

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
