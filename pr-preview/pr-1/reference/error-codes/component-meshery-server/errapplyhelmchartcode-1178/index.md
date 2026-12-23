# ErrApplyHelmChartCode-1178

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1178` (`ErrApplyHelmChartCode-1178`)
- **Severity:** Alert

## Short description

Error occurred while applying Helm Chart

## Probable cause

- Kubernetes cluster might not be connected
- Leftover resources from partial install

## Suggested remediation

- Try reinstalling
- Try reconnecting your kubernetes cluster
- Clean up artifacts from preinstalled helm release manually

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
