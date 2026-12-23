# ErrTelemetrySizeCode-1493

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1493` (`ErrTelemetrySizeCode-1493`)
- **Severity:** Alert

## Short description

Telemetry response exceeds Meshery's 16 MiB limit

## Probable cause

- The upstream response contains more data than Meshery can return.

## Suggested remediation

- Reduce the response size, then retry.
- For panel queries, shorten the time range or use more selective label matchers.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
