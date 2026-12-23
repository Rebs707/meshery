# ErrNilOutputWriterCode-1032

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1032` (`ErrNilOutputWriterCode-1032`)
- **Severity:** Alert

## Short description

Output writer is nil

## Long description

QueuingWriter was invoked without a non-nil downstream output.Writer

## Probable cause

- QueuingWriter was constructed or called with a nil Writer

## Suggested remediation

- Construct QueuingWriter via NewQueuingWriter with a valid downstream output.Writer

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
