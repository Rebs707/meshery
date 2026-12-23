# ErrTelemetryGrafanaCode-1430

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1430` (`ErrTelemetryGrafanaCode-1430`)
- **Severity:** Alert

## Probable cause

- The Grafana instance is unreachable or returned an error.
- The stored credential (API key / basic auth) is missing, expired, or lacks permission.
- The connection's URL is incorrect.

## Suggested remediation

- Verify the Grafana URL is reachable from the Meshery server and that the connection's credential is valid, then retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
