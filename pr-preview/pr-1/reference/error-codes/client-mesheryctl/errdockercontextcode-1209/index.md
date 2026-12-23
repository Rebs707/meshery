# ErrDockerContextCode-1209

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1209` (`ErrDockerContextCode-1209`)
- **Severity:** Fatal

## Short description

Docker context issue

## Probable cause

- The Docker context selected is not configured properly to connect to the Docker daemon

## Suggested remediation

- Please ensure that the correct Docker context is selected and configured properly to connect to the Docker daemon. Use `docker context ls` to list all available contexts and `docker context inspect [context-name]` to inspect the configuration of a specific context.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
