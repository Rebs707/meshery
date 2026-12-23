# ErrPolicyEvalCode-1418

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1418` (`ErrPolicyEvalCode-1418`)
- **Severity:** Alert

## Short description

Relationship policy evaluation failed

## Probable cause

- A registered relationship policy returned an error during evaluation.
- A cycle or invalid declaration in the design triggered an engine panic recovered as an error.

## Suggested remediation

- Inspect server logs for the underlying policy error. If the design has recently been edited, revert the most recent change and retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
