# ErrNoOperatorChartPublishedCode-1468

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1468` (`ErrNoOperatorChartPublishedCode-1468`)
- **Severity:** Alert

## Short description

No Meshery Operator Helm chart is published

## Probable cause

- The chart repository index was served from an unexpected location, its published charts were removed, or it currently carries only prerelease charts, which Meshery never selects on its own.

## Suggested remediation

- To deploy a prerelease chart deliberately, set operator.version on the Kubernetes connection to that exact version.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
