# ErrOperatorChartNotPublishedCode-1470

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1470` (`ErrOperatorChartNotPublishedCode-1470`)
- **Severity:** Alert

## Short description

Meshery Operator chart version is not published

## Probable cause

- The configured chart version was mistyped, or it was never published to the Meshery Helm chart repository.

## Suggested remediation

- Set operator.version to a published chart version, or clear it to track this Meshery Server release. This error's cause names the newest published version.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
