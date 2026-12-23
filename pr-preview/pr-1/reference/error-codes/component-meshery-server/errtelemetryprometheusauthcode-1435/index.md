# ErrTelemetryPrometheusAuthCode-1435

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1435` (`ErrTelemetryPrometheusAuthCode-1435`)
- **Severity:** Alert

## Short description

Prometheus rejected the connection's credential

## Probable cause

- The API key / token is missing, expired, or invalid.
- The credential lacks permission for this operation.

## Suggested remediation

- Update the connection with a valid Prometheus credential that has the required permissions, then retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
