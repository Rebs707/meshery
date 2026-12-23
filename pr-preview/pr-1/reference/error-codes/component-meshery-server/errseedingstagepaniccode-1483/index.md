# ErrSeedingStagePanicCode-1483

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1483` (`ErrSeedingStagePanicCode-1483`)
- **Severity:** Alert

## Short description

Meshery Server recovered from a fault while seeding its registry

## Probable cause

- An unexpected condition was hit while seeding, either at startup or while reseeding after a database reset

## Suggested remediation

- Meshery Server is still serving, but whatever the faulting stage contributes may be missing or incomplete. Report the stack trace above at https://github.com/meshery/meshery/issues/new/choose, then seed again - restart Meshery Server, or re-run the reset that triggered the seeding

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
