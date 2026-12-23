# ErrInProcessCloudAuthFallbackCode-11348

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11348` (`ErrInProcessCloudAuthFallbackCode-11348`)
- **Severity:** None

## Short description

Falling back to the exec credential plugin for the managed Kubernetes cluster

## Probable cause

- The Meshery process has no usable cloud credentials for the cluster's account or project
- The cloud credentials are misconfigured, for example a mistyped role ARN or an expired Application Default Credentials login

## Suggested remediation

- No action is needed if the exec credential plugin is meant to authenticate
- To mint tokens in process, fix the cloud credentials available to the Meshery process; setup is retried periodically

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
