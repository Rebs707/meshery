# ErrPolicyEvalTimeoutCode-1417

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1417` (`ErrPolicyEvalTimeoutCode-1417`)
- **Severity:** Alert

## Short description

Relationship policy evaluation timed out

## Probable cause

- The design is large enough that the policy engine needs more than the configured timeout.
- One of the relationship policies under evaluation is in a slow path or infinite loop.

## Suggested remediation

- Increase the POLICY_EVAL_TIMEOUT setting (default 3m) if the design genuinely needs more time, or retry with a smaller design.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
