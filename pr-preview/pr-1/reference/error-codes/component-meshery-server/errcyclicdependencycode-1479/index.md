# ErrCyclicDependencyCode-1479

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1479` (`ErrCyclicDependencyCode-1479`)
- **Severity:** Alert

## Short description

The components of a design depend on each other in a loop

## Probable cause

- Two or more components of the design declare a dependency on each other, either directly or through a chain of other components

## Suggested remediation

- Open the design in Meshery and remove one of the dependencies that closes the loop, then try again

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
