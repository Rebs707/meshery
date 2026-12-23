# ErrUpdateResourceCode-1012

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1012` (`ErrUpdateResourceCode-1012`)
- **Severity:** Alert

## Short description

Unable to update the resource

## Probable cause

- A status patch or resource update conflicted or was rejected by the API server

## Suggested remediation

- Check for concurrent writers and confirm the operator RBAC grants update on the resource and its status; the controller will retry

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
