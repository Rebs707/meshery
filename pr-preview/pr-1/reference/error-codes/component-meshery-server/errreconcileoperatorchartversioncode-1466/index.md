# ErrReconcileOperatorChartVersionCode-1466

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1466` (`ErrReconcileOperatorChartVersionCode-1466`)
- **Severity:** Alert

## Short description

Error deploying Meshery Operator at the configured chart version

## Probable cause

- The requested Meshery Operator Helm chart version does not exist in the chart repository, or the cluster rejected the Helm release.

## Suggested remediation

- Confirm the chart version exists in the Meshery Operator Helm repository, or clear operator.version to track the Meshery Server release.
- Confirm the cluster is reachable and the Meshery namespace is writable.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
