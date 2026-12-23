# ErrJetStreamUnavailableCode-11356

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11356` (`ErrJetStreamUnavailableCode-11356`)
- **Severity:** None

## Short description

JetStream is unavailable

## Probable cause

- JetStream is not enabled on the NATS server
- The stream has not been created yet

## Suggested remediation

- Enable JetStream on the broker
- Create the stream with EnsureStream before publishing or subscribing

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
