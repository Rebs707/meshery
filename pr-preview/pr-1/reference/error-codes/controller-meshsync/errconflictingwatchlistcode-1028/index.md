# ErrConflictingWatchListCode-1028

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1028` (`ErrConflictingWatchListCode-1028`)
- **Severity:** Alert

## Short description

Conflicting MeshSync watch-list configuration

## Long description

Both whitelisted and blacklisted resources are set simultaneously, which is not supported

## Probable cause

- Both whitelist and blacklist are populated in spec.watch-list

## Suggested remediation

- Specify either whitelist or blacklist in spec.watch-list, not both

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
