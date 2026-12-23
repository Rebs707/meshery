# ErrOperatorChartSubstitutedCode-1471

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1471` (`ErrOperatorChartSubstitutedCode-1471`)
- **Severity:** Alert

## Short description

Meshery Operator was deployed at a different chart version than this server's release

## Probable cause

- The chart version matching this Meshery Server release is either not published yet or is too old to deploy successfully.

## Suggested remediation

- No action is required. To choose the chart version yourself, set operator.version on the Kubernetes connection.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
