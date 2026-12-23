# ErrIgnoredDependencyCode-1528

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1528` (`ErrIgnoredDependencyCode-1528`)
- **Severity:** Alert

## Short description

An ignored component depends on a component being removed

## Probable cause

- The component you are removing is still in the dependsOn list of the ignored component

## Suggested remediation

- If you want to remove both components, enable the ignored one before you undeploy. Only remove the dependency if the ignored component can run on its own.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
