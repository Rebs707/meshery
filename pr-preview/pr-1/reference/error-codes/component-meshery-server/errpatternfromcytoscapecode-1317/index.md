# ErrPatternFromCytoscapeCode-1317

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1317` (`ErrPatternFromCytoscapeCode-1317`)
- **Severity:** Alert

## Short description

Could not create design file from given cytoscape

## Probable cause

- Invalid cytoscape body
- Service name is empty for one or more services
- _data does not have correct data

## Suggested remediation

- Make sure cytoscape is valid
- Check if valid service name was passed in the request
- Make sure _data field has "settings" field

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
