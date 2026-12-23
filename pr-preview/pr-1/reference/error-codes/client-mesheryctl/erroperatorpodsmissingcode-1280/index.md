# ErrOperatorPodsMissingCode-1280

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1280` (`ErrOperatorPodsMissingCode-1280`)
- **Severity:** Alert

## Short description

Meshery Operator is not running

## Long description

Meshery Operator is not running. No matching pods were found in the meshery namespace.

## Probable cause

- The Operator may be missing or its Deployment may not have created pods yet.

## Suggested remediation

- Check the Meshery Operator Deployment and pod events in the meshery namespace.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
