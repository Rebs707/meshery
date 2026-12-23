# ErrPrerequisitesNotMetCode-1279

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1279` (`ErrPrerequisitesNotMetCode-1279`)
- **Severity:** Alert

## Short description

Meshery prerequisites not met

## Long description

One or more preflight checks failed for the platform of the current context

## Probable cause

- Docker is not running or not reachable, or the Kubernetes cluster in your kubeconfig is not reachable or below the minimum supported version.

## Suggested remediation

- Fix the checks marked `!!` in the output above, then run `mesheryctl system check --preflight` again. Verify the platform of your current context with `mesheryctl system context view`.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
