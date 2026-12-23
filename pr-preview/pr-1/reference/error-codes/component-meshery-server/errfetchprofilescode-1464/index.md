# ErrFetchProfilesCode-1464

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1464` (`ErrFetchProfilesCode-1464`)
- **Severity:** Alert

## Short description

Error failed to fetch performance profiles

## Probable cause

- The performance profiles could not be read from the database
- The performance_profiles table is out of sync with the performance profile model

## Suggested remediation

- Inspect the underlying database error reported above
- Make sure the Meshery database schema is up to date with the running Meshery Server

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
