# ErrSymlinkedRootCode-11334

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11334` (`ErrSymlinkedRootCode-11334`)
- **Severity:** Alert

## Short description

Could not list a root that is a symbolic link

## Probable cause

- The configured root names a committed symbolic link rather than a directory or a file

## Suggested remediation

- Walk or WalkContext the same configuration instead, which clones the repository and reads through the link
- Configure the root the link points at rather than the link itself

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
