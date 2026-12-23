# ErrInvalidPolicyPaginationCode-11336

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11336` (`ErrInvalidPolicyPaginationCode-11336`)
- **Severity:** Alert

## Short description

Policy limit and offset must be non-negative

## Long description

The policy filter contains a negative pagination value

## Probable cause

- Limit and offset values must be zero or positive

## Suggested remediation

- Set limit and offset to zero or a positive value

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
