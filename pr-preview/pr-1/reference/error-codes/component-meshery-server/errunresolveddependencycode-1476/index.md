# ErrUnresolvedDependencyCode-1476

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1476` (`ErrUnresolvedDependencyCode-1476`)
- **Severity:** Alert

## Short description

A component depends on something that is not a component of the design

## Probable cause

- The component that was depended upon has been renamed or removed while the dependency on it was left in place

## Suggested remediation

- Open the design in Meshery and either restore a component with the name that was depended upon, or remove that dependency

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
