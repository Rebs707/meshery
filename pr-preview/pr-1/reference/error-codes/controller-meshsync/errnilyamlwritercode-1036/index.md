# ErrNilYAMLWriterCode-1036

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1036` (`ErrNilYAMLWriterCode-1036`)
- **Severity:** Alert

## Short description

YAML writer is nil

## Long description

YAMLWriter was invoked with a nil receiver, nil writeCloser, or after Close

## Probable cause

- YAMLWriter was not initialized via NewYAMLWriter or was already closed

## Suggested remediation

- Construct YAMLWriter via NewYAMLWriter and avoid calling Write or Close after Close

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
