# ErrIDLookupUnstableCode-1286

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1286` (`ErrIDLookupUnstableCode-1286`)
- **Severity:** Alert

## Short description

Item list changed during lookup

## Long description

The item list changed while mesheryctl was reading it

## Probable cause

- Another client modified the list between page requests.

## Suggested remediation

- Retry the command once the list is no longer being modified, or provide the full ID instead of a name prefix.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
