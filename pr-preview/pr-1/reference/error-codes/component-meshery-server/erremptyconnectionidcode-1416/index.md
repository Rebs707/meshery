# ErrEmptyConnectionIDCode-1416

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1416` (`ErrEmptyConnectionIDCode-1416`)
- **Severity:** Alert

## Short description

Empty connection ID

## Long description

No connection ID was supplied in the canonical `connectionId` query parameter (the legacy `connection_id` spelling is also accepted during the Phase 2 deprecation window).

## Probable cause

- The client did not pass `connectionId` in the query string.
- A URL template did not get its parameter substituted.

## Suggested remediation

- Pass the connection ID of the Kubernetes context to be pinged, e.g. /api/system/kubernetes/ping?connectionId=\<id>.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
