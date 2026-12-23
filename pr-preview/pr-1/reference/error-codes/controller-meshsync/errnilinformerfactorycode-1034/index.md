# ErrNilInformerFactoryCode-1034

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1034` (`ErrNilInformerFactoryCode-1034`)
- **Severity:** Alert

## Short description

Informer factory is nil

## Long description

Dynamic shared informer factory is nil when executing pipeline step

## Probable cause

- Pipeline step was invoked with a nil informer factory

## Suggested remediation

- Ensure a non-nil DynamicSharedInformerFactory is provided before running the discovery pipeline

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
