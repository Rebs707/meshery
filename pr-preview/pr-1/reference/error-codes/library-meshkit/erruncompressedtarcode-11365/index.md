# ErrUncompressedTarCode-11365

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11365` (`ErrUncompressedTarCode-11365`)
- **Severity:** Critical

## Probable cause

- The archive was created as an uncompressed .tar, but archives required to be compressed.

## Suggested remediation

- Compress the .tar file to .tgz or .tar.gz and try again.
- If it is a Helm chart archive, create using 'helm package' or gzip the archive before uploading.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
