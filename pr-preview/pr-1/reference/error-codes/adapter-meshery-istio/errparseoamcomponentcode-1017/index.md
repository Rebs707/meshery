# ErrParseOAMComponentCode-1017

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** adapter / meshery-istio
- **Code:** `meshery-istio-1017` (`ErrParseOAMComponentCode-1017`)
- **Severity:** Alert

## Short description

error parsing the component

## Long description

Error occurred while parsing application component in the OAM request made by Meshery server

## Probable cause

- Could not unmarshall configuration component received via ProcessOAM gRPC call into a valid Component struct

## Suggested remediation

- Check if Meshery Server is creating valid component for ProcessOAM gRPC call. This error should never happen and can be reported as a bug in Meshery Server. Also check if Meshery Server and adapters are referring to same component struct provided in MeshKit.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
