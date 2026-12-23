# ErrMissingResultIDCode-1406

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1406` (`ErrMissingResultIDCode-1406`)
- **Severity:** Alert

## Short description

Missing result id in request

## Long description

No result id was supplied in the URL path

## Probable cause

- The client did not include a result identifier

## Suggested remediation

- Provide the result id in the request URL, for example /api/perf/profile/result/{id}

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
