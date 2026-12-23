# ErrControllersConfigInvalidCode-1437

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1437` (`ErrControllersConfigInvalidCode-1437`)
- **Severity:** Alert

## Short description

Invalid controllers configuration.

## Probable cause

- The submitted Meshery Operator / MeshSync / Broker configuration violates a validation rule.

## Suggested remediation

- Correct the highlighted field and resubmit. Replica counts must be 1-10, a watch list sets at most one of whitelist or blacklist, and load-balancer settings require the LoadBalancer service type.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
