# ErrGetEnvironmentsCode-1446

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1446` (`ErrGetEnvironmentsCode-1446`)
- **Severity:** Alert

## Short description

Unable to fetch environments

## Probable cause

- Your account does not have permission to list environments in this organization.
- The organization identifier in the request does not exist or is not one you belong to.
- The provider could not be reached or returned an error.

## Suggested remediation

- Confirm you are a member of the selected organization and that your role grants read access to environments. If the organization is correct, retry once the provider is reachable.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
