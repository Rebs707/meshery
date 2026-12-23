# ErrAuthSecretMissingTokenCode-1025

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-operator
- **Code:** `meshery-operator-1025` (`ErrAuthSecretMissingTokenCode-1025`)
- **Severity:** Alert

## Short description

Broker authentication Secret does not contain a valid token

## Probable cause

- The broker authentication Secret was created without a token, or the token has not been generated yet

## Suggested remediation

- Wait for the Broker controller to generate/repair the token, or recreate the meshery-nats-auth Secret with a valid token

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
