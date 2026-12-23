# ErrSeedingConnectionsCode-1462

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1462` (`ErrSeedingConnectionsCode-1462`)
- **Severity:** Alert

## Short description

Failed to seed Meshery's system-owned connections

## Probable cause

- The registry could not be read for registered connection definitions
- Meshery's database is unreachable or its connections table could not be queried

## Suggested remediation

- Confirm Meshery's database is reachable and that model registration completed; the connections are seeded again on the next restart

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
