# ErrAmbiguousDependencyCode-1477

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1477` (`ErrAmbiguousDependencyCode-1477`)
- **Severity:** Alert

## Short description

A component depends on a name that more than one component of the design carries

## Probable cause

- Component names are not required to be unique within a design, and more than one component was given the same name

## Suggested remediation

- Open the design in Meshery and rename those components so that the one being depended upon is uniquely named

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
