# ErrNoTarInsideOCICode-11295

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11295` (`ErrNoTarInsideOCICode-11295`)
- **Severity:** Alert

## Short description

No tar file found inside OCI image

## Long description

Unable to locate the compressed file(.tar.gz) inside the OCI image.

## Probable cause

- The OCI image does not contain a ziped file.

## Suggested remediation

- Verify that the OCI image contains a ziped file.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
