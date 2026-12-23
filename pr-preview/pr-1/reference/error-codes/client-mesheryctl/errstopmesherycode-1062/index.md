# ErrStopMesheryCode-1062

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1062` (`ErrStopMesheryCode-1062`)
- **Severity:** Alert

## Short description

Error stopping Meshery

## Probable cause

- Meshery server is not stopped, some of the docker containers are still running

## Suggested remediation

- Verify all docker containers of Meshery server are stopped

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
