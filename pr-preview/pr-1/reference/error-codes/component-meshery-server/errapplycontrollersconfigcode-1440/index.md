# ErrApplyControllersConfigCode-1440

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1440` (`ErrApplyControllersConfigCode-1440`)
- **Severity:** Alert

## Short description

Error applying controllers configuration to the cluster

## Probable cause

- The MeshSync or Broker custom resource could not be patched, or the MeshSync deployment overlay could not be applied.
- The Meshery Operator may not be deployed on the target cluster yet.

## Suggested remediation

- Confirm the cluster is reachable and the Meshery Operator is deployed (operator deployment mode).
- Retry the change; configuration is re-applied whenever the connection reconnects.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
