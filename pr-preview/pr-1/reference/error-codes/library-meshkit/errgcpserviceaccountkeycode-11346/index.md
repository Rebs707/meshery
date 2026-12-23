# ErrGCPServiceAccountKeyCode-11346

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11346` (`ErrGCPServiceAccountKeyCode-11346`)
- **Severity:** Alert

## Short description

Unusable Google Cloud service-account key

## Probable cause

- The supplied JSON is malformed or is not a service_account key
- The key names a token_uri other than https://oauth2.googleapis.com/token
- Google rejected the key, for example because it was deleted or disabled, or the token endpoint could not be reached

## Suggested remediation

- Supply a current JSON key file downloaded for a Google Cloud service account, unmodified

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
