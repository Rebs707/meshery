# ErrOperatorPodsUnreadyCode-1281

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1281` (`ErrOperatorPodsUnreadyCode-1281`)
- **Severity:** Alert

## Short description

Meshery Operator has no ready pods

## Long description

Meshery Operator has no ready pods. Matching pods exist, but none are ready and non-terminating.

## Probable cause

- The Operator pods may be starting, restarting, or terminating.

## Suggested remediation

- Check the Operator pod events and logs, then rerun mesheryctl system check --operator.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
