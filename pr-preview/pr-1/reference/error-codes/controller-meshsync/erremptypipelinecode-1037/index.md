# ErrEmptyPipelineCode-1037

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** controller / meshsync
- **Code:** `meshsync-1037` (`ErrEmptyPipelineCode-1037`)
- **Severity:** Alert

## Short description

Empty pipeline configuration

## Probable cause

- Pipeline execution was invoked with zero stages or a stage containing zero steps

## Suggested remediation

- Populate at least one stage and step before calling Pipeline.Run

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
