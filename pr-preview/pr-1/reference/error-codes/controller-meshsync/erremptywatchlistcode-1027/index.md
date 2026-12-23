# ErrEmptyWatchListCode-1027

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1027` (`ErrEmptyWatchListCode-1027`)
- **Severity:** Alert

## Short description

Empty MeshSync watch-list configuration

## Long description

Both whitelisted and blacklisted resources are empty in the MeshSync watch-list

## Probable cause

- Neither whitelist nor blacklist contains any entries in the watch-list configuration

## Suggested remediation

- Specify either a non-empty whitelist or a non-empty blacklist in spec.watch-list

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
