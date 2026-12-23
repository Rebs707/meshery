# ErrReloadWatchListCode-1021

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1021` (`ErrReloadWatchListCode-1021`)
- **Severity:** Alert

## Short description

Error reloading the MeshSync watch-list; the current watch-list stays in effect

## Probable cause

- spec.watch-list in the MeshSync custom resource is invalid, for example malformed JSON or both whitelist and blacklist set

## Suggested remediation

- Fix spec.watch-list in the meshery-meshsync custom resource; MeshSync applies it as soon as it is valid

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
