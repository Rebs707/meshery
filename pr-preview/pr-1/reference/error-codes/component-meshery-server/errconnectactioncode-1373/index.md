# ErrConnectActionCode-1373

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1373` (`ErrConnectActionCode-1373`)
- **Severity:** Critical

## Short description

Error connect action

## Probable cause

- Fail to perform connect action for the kubernetes machine

## Suggested remediation

- Check if token is passed machine from golang context correctly
- Check if there is connection data stored in database for this kubernetes machine

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
