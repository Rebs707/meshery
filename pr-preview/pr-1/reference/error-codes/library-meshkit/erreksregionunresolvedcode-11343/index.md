# ErrEKSRegionUnresolvedCode-11343

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11343` (`ErrEKSRegionUnresolvedCode-11343`)
- **Severity:** Alert

## Short description

AWS region is not configured for EKS token minting

## Probable cause

- The exec stanza has no --region flag, no AWS_REGION or AWS_DEFAULT_REGION env entry, and the process environment and shared config name no region either

## Suggested remediation

- Add --region to the exec stanza arguments, or set AWS_REGION for the Meshery process

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
