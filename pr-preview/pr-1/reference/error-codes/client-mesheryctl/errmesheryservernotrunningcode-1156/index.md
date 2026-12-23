# ErrMesheryServerNotRunningCode-1156

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1156` (`ErrMesheryServerNotRunningCode-1156`)
- **Severity:** Alert

## Short description

Meshery Server is not running

## Probable cause

- Meshery Server is not running or is unreachable
- Docker or Kubernetes environment is not ready
- Network connectivity issues

## Suggested remediation

- Start Meshery Server with `mesheryctl system start`
- Verify system readiness with `mesheryctl system check --preflight`
- Check your network connection and firewall settings

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
