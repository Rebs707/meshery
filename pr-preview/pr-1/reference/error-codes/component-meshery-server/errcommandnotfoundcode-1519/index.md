# ErrCommandNotFoundCode-1519

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1519` (`ErrCommandNotFoundCode-1519`)
- **Severity:** Alert

## Short description

No shell or command available in this container

## Probable cause

- The container runs a minimal image (distroless or scratch) that ships without a shell.
- The requested `command` is not installed in the image or is not on its PATH.

## Suggested remediation

- Open the container's logs console instead; it does not need a shell.
- Request a command that exists in the image with the `command` query parameter.
- Attach an ephemeral debug container that has a shell, e.g. `kubectl debug -it <pod> --image=busybox --target=<container>`.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
