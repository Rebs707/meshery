# ErrDetectServiceWithNameCode-1149

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1149` (`ErrDetectServiceWithNameCode-1149`)
- **Severity:** Alert

## Short description

Unable to get services from the cluster with the name given in names parameter

## Probable cause

- Kubernetes API server might not be reachable from the Meshery server
- Requested resource might not reachable from Meshery server

## Suggested remediation

- Make sure kubernetes API server is reachable from meshery server
- Make sure the network connectivity is up between meshery server and the service endpoint

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
