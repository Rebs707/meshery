# ErrPublishDurableCode-11355

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11355` (`ErrPublishDurableCode-11355`)
- **Severity:** Alert

## Short description

Durable publish failed

## Probable cause

- NATS is unhealthy
- The publish timed out before the stream stored the message

## Suggested remediation

- Make sure NATS is up and running
- Retry the publish with the same idempotency key. Without a key, a retry can store the message twice

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
