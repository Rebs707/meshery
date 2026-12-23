# ErrNoMesheryReleasesFoundCode-1472

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1472` (`ErrNoMesheryReleasesFoundCode-1472`)
- **Severity:** Alert

## Short description

No Meshery releases were found

## Long description

The GitHub releases listing for meshery/meshery returned no tags.

## Probable cause

- GitHub returned an empty or filtered release listing, possibly because the request was rate-limited.

## Suggested remediation

- Retry later. This only affects the reported latest-version comparison; Meshery continues to run.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
