# ErrOperatorChartNotPinnedCode-1469

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1469` (`ErrOperatorChartNotPinnedCode-1469`)
- **Severity:** Alert

## Short description

Meshery Operator chart version is not a released version

## Probable cause

- A moving tag (for example stable-latest or edge-latest) or a non-version string was configured as the operator chart version.

## Suggested remediation

- Set operator.version to a released chart version, or clear it to track this Meshery Server release. This error's cause names the newest released version.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
