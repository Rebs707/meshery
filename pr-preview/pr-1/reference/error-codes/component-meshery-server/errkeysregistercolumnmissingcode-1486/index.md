# ErrKeysRegisterColumnMissingCode-1486

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1486` (`ErrKeysRegisterColumnMissingCode-1486`)
- **Severity:** Alert

## Short description

Meshery Server could not determine which keys to register with the Local Provider

## Probable cause

- The header row of the keys file was renamed or dropped, so no row could be selected for registration and nothing is seeded from this file; on a fresh or reset database the Key table stays empty, while previously seeded keys are left untouched

## Suggested remediation

- Restore the missing header in server/permissions/keys.csv (or the file KEYS_PATH points at) and restart Meshery Server so keys seed again

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
