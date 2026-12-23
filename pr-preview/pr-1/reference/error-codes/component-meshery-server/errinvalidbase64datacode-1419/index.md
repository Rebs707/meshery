# ErrInvalidBase64DataCode-1419

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1419` (`ErrInvalidBase64DataCode-1419`)
- **Severity:** Alert

## Short description

Invalid base64 data

## Probable cause

- The supplied payload was not a valid base64-encoded string.
- The payload may have been corrupted in transit or encoded with the wrong alphabet (URL-safe vs. standard).

## Suggested remediation

- Verify the client is base64-encoding the file with the standard alphabet before sending it.
- If the payload was hand-edited, re-encode it from the source bytes and retry.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
