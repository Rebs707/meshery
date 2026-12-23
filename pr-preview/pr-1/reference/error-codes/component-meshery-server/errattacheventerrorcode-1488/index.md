# ErrAttachEventErrorCode-1488

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1488` (`ErrAttachEventErrorCode-1488`)
- **Severity:** Alert

## Short description

An event's metadata.error was kept in its legacy form

## Probable cause

- The error the event reports carries no MeshKit error code
- The MeshKit error's causes or matched causes break the schemas EventError contract

## Suggested remediation

- Report the error the event reports as a MeshKit error with a code
- Fix the probable causes of the MeshKit error, or the matched cause ids its producer names, so they satisfy the EventError contract

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
