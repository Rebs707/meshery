# ErrParseOAMConfigCode-1019

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** adapter / meshery-traefik-mesh
- **Code:** `meshery-traefik-mesh-1019` (`ErrParseOAMConfigCode-1019`)
- **Severity:** Alert

## Short description

error parsing the configuration

## Long description

Error occurred while parsing configuration in the request made by Meshery Server

## Probable cause

- Could not unmarshall OAM config received via ProcessOAM gRPC call into a valid Config struct

## Suggested remediation

- Check if Meshery Server is creating valid config for ProcessOAM gRPC call. This error should never happen and can be reported as a bug in Meshery Server. Also, confirm that Meshery Server and Adapters are referring to same config struct provided in MeshKit

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
