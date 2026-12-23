# ErrUnknownPlanNodeCode-1478

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1478` (`ErrUnknownPlanNodeCode-1478`)
- **Severity:** Alert

## Short description

The execution plan refers to a component that is not part of it

## Probable cause

- The design is internally inconsistent: it declares a dependency on a component that it does not contain

## Suggested remediation

- Open the design in Meshery, remove or repoint the dangling dependency, and try again

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
