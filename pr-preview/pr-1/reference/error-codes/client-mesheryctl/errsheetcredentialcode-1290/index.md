# ErrSheetCredentialCode-1290

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1290` (`ErrSheetCredentialCode-1290`)
- **Severity:** Alert

## Short description

Invalid Google Sheets credential

## Probable cause

- The credential is not a base64-encoded Google service account key
- The decoded service account key is not valid JSON or is missing fields

## Suggested remediation

- Pass the service account key JSON base64-encoded, for example "$(base64 \< service-account.json)"
- Download a fresh key for the service account from the Google Cloud console

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
