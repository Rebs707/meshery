# ErrInvalidDesignVersionCode-1496

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1496` (`ErrInvalidDesignVersionCode-1496`)
- **Severity:** Alert

## Short description

Invalid design version

## Probable cause

- The design file's version is not semver, so a next version cannot be computed from it
- Older tooling wrote arbitrary version strings into design files

## Suggested remediation

- Set the design file's version to a semver string such as 0.0.1 and save again

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
