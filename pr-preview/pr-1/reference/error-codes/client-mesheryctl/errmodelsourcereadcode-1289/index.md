# ErrModelSourceReadCode-1289

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** client / mesheryctl
- **Code:** `mesheryctl-1289` (`ErrModelSourceReadCode-1289`)
- **Severity:** Fatal

## Short description

Unable to read the model files

## Probable cause

- The model folder or a file in it cannot be read, the model folder holds a file that is not a regular file, directory or symlink (such as a socket or named pipe), or the temporary directory is not writable

## Suggested remediation

- Check that the model folder and everything in it is readable and holds only regular files, directories and symlinks, and that the temporary directory (TMPDIR) is writable and has free disk space

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
