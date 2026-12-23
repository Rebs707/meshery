# ErrStartingMetricsServerCode-1530

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1530` (`ErrStartingMetricsServerCode-1530`)
- **Severity:** Alert

## Short description

Error starting Prometheus metrics server

## Probable cause

- Check if METRICS_PORT is already bound to another process

## Suggested remediation

- Specify an open port for METRICS_PORT or unset it to disable

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
