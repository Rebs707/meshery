# ErrUnsafeFilePathCode-1443

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1443` (`ErrUnsafeFilePathCode-1443`)
- **Severity:** Alert

## Short description

Unsafe file path requested

## Probable cause

- The requested file path resolves outside the directories these endpoints are permitted to serve (the Meshery log directory under ~/.meshery/logs)

## Suggested remediation

- Request only files that live under ~/.meshery/logs; paths outside it, or symlinks that escape it, are rejected

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
