# ErrUpgradeCode-1513

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1513` (`ErrUpgradeCode-1513`)
- **Severity:** Alert

## Short description

Failed to upgrade connection to a WebSocket

## Probable cause

- The client is not speaking the WebSocket protocol.
- The request's Origin header does not match the server's host and is not in the allowed-origins list.
- An intermediate proxy stripped the upgrade headers.

## Suggested remediation

- Open the console from the Meshery UI, which is served from an allowed origin.
- If Meshery is behind a proxy, configure it to forward `Upgrade` and `Connection` headers.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
