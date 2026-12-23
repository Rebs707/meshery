# ErrEncodeResponseCode-1374

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1374` (`ErrEncodeResponseCode-1374`)
- **Severity:** Alert

## Short description

failed to encode and write response

## Probable cause

- Client may have disconnected before the response was fully written
- Response data could not be serialized to JSON

## Suggested remediation

- If the issue persists, check server logs for details

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
