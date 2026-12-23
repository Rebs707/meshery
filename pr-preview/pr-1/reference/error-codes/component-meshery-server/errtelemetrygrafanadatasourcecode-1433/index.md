# ErrTelemetryGrafanaDatasourceCode-1433

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1433` (`ErrTelemetryGrafanaDatasourceCode-1433`)
- **Severity:** Alert

## Probable cause

- The dashboard references a datasource by a name or uid that does not exist in this Grafana instance.
- The datasource is provisioned only in a different environment.
- The connection's credential cannot list datasources, so a name could not be resolved to a uid.

## Suggested remediation

- Confirm the datasource exists in this Grafana instance and that the connection's credential has permission to read datasources.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
