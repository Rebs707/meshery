# ErrSubscribeDurableCode-11357

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11357` (`ErrSubscribeDurableCode-11357`)
- **Severity:** Alert

## Short description

Durable subscribe failed

## Probable cause

- NATS is unhealthy
- The consumer configuration conflicts with an existing consumer of the same name

## Suggested remediation

- Make sure NATS is up and running
- Check the existing consumer configuration or use another durable name

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
