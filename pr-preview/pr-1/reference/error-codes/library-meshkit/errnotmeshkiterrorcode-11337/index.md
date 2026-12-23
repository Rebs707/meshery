# ErrNotMeshkitErrorCode-11337

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11337` (`ErrNotMeshkitErrorCode-11337`)
- **Severity:** Alert

## Short description

The error is not a MeshKit error

## Long description

The error has no MeshKit error code

## Probable causes

Each cause lists the remediations that address it.

### The error was created without errors.New, errors.NewV2 or errors.NewV3, so it has no error code.

- Wrap the failure in a MeshKit error defined in the package's error.go, or report it in the event description instead of metadata.error.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
