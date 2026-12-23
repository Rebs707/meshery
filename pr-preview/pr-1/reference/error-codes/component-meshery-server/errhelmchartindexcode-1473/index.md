# ErrHelmChartIndexCode-1473

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1473` (`ErrHelmChartIndexCode-1473`)
- **Severity:** Alert

## Short description

Unable to read the Helm chart repository index.

## Probable cause

- The Helm chart repository is unreachable, returned an error, or served an index that is not valid YAML. Meshery Server may have no outbound network access, or the repository may be temporarily unavailable.

## Suggested remediation

- Confirm that the chart repository named in this error's cause is reachable from the Meshery Server pod or container, then retry. If Meshery runs behind a proxy, confirm the proxy environment variables are set on the server.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
