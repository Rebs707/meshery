# ErrInvalidDependencyCode-1475

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1475` (`ErrInvalidDependencyCode-1475`)
- **Severity:** Alert

## Short description

A component declares its dependencies in a form Meshery cannot read

## Probable cause

- The design was written by a tool that spells the dependsOn entry differently, or was hand-edited outside of Meshery

## Suggested remediation

- Edit the design so that the dependsOn entry on that component is a list of the names of other components in the same design

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
