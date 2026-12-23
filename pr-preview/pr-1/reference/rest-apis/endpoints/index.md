# REST API Reference

> Meshery REST API Reference

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

128 API endpoints across 16 resources. This reference is generated from the [OpenAPI schema](https://raw.githubusercontent.com/meshery/meshery/master/docs/data/openapi.yml) used by the Meshery docs.

Resources:

- Connection API ConnectionDefinitions (5)
- Connection API Connections (12)
- Console (3)
- Credential (5)
- Design (1)
- Environment (6)
- Evaluation (1)
- Events (6)
- Key (1)
- Meshery (4)
- Organization (14)
- Performance (7)
- Registry (28)
- System (12)
- User (6)
- Workspace (17)

## Connection API ConnectionDefinitions

### GET /api/registry/connections

List connection definitions

Returns a paginated list of connection definitions registered in the registry, optionally filtered by model or kind.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/connections`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/connections`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Page number |
| `pageSize` | query | integer | No | Number of items per page |
| `search` | query | string | No | Search term |
| `order` | query | string | No | Sort order |
| `model` | query | string | No | Filter by the name of the model the connection definition belongs to |
| `kind` | query | array of string | No | Filter by connection kind (e.g., kubernetes, prometheus, grafana) |

#### Responses

##### 200 (`application/json`)

Paginated list of connection definitions

Represents a page of connection definitions with meta information about the total count

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionDefinitions` | array of schema | Yes | List of connection definitions on this page |
| `totalCount` | integer | Yes | Total number of connection definitions on all pages |
| `page` | integer | Yes | Current page number |
| `pageSize` | integer | Yes | Number of elements per page |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/registry/connections

Register a connection definition

Register a new connection definition into the registry.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/connections`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/connections`

#### Request body

Required, `application/json`.

Payload for registering (creating) or updating a connection definition. Contains only client-settable fields; server-generated fields such as createdAt, updatedAt, and deletedAt are excluded.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionSchema` | object | No | Schema for connections of this kind. |
| `credentialSchema` | object | No | Schema for the credential associated with connections of this kind. |
| `description` | string | No | Human-readable description of the connection definition and its purpose. |
| `id` | string (uuid) | No | Existing connection definition ID for updates; omit on create. |
| `kind` | string | Yes | Connection kind (e.g., kubernetes, prometheus, grafana) |
| `metadata` | object | No | Kind-specific connection metadata |
| `modelReference` | object | No | Reference to the registered model that owns this connection definition. |
| `name` | string | Yes | Connection definition name |
| `schemaVersion` | string | No | Specifies the version of the schema the definition conforms to. |
| `status` | string | Yes | Connection Status Value |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `subType` | string | Yes | Connection sub-type (cloud, identity, metrics, chat, git, orchestration) |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status. |
| `type` | string | Yes | Connection type (platform, telemetry, collaboration) |
| `url` | string (uri) | No | URL of the remote resource connections of this kind point to. |

#### Responses

##### 201 (`application/json`)

Connection definition registered

A connection definition is an uninitialized connection, authored per-model (in a model's `connections/` folder) and registered into the registry alongside components and relationships. It conforms to the connection schema; the dynamic, kind-specific shape is carried in `metadata`. The `model` association scopes the definition to its owning model.

Schema: `schema`

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/registry/connections/{connectionDefinitionId}

Get connection definition by ID

Returns a specific connection definition by its ID.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/connections/{connectionDefinitionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/connections/{connectionDefinitionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionDefinitionId` | path | string (uuid) | Yes | Connection definition ID |

#### Responses

##### 200 (`application/json`)

Connection definition details

A connection definition is an uninitialized connection, authored per-model (in a model's `connections/` folder) and registered into the registry alongside components and relationships. It conforms to the connection schema; the dynamic, kind-specific shape is carried in `metadata`. The `model` association scopes the definition to its owning model.

Schema: `schema`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/registry/connections/{connectionDefinitionId}

Update a connection definition

Update an existing connection definition.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/connections/{connectionDefinitionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/connections/{connectionDefinitionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionDefinitionId` | path | string (uuid) | Yes | Connection definition ID |

#### Request body

Required, `application/json`.

Payload for registering (creating) or updating a connection definition. Contains only client-settable fields; server-generated fields such as createdAt, updatedAt, and deletedAt are excluded.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionSchema` | object | No | Schema for connections of this kind. |
| `credentialSchema` | object | No | Schema for the credential associated with connections of this kind. |
| `description` | string | No | Human-readable description of the connection definition and its purpose. |
| `id` | string (uuid) | No | Existing connection definition ID for updates; omit on create. |
| `kind` | string | Yes | Connection kind (e.g., kubernetes, prometheus, grafana) |
| `metadata` | object | No | Kind-specific connection metadata |
| `modelReference` | object | No | Reference to the registered model that owns this connection definition. |
| `name` | string | Yes | Connection definition name |
| `schemaVersion` | string | No | Specifies the version of the schema the definition conforms to. |
| `status` | string | Yes | Connection Status Value |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `subType` | string | Yes | Connection sub-type (cloud, identity, metrics, chat, git, orchestration) |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status. |
| `type` | string | Yes | Connection type (platform, telemetry, collaboration) |
| `url` | string (uri) | No | URL of the remote resource connections of this kind point to. |

#### Responses

##### 200 (`application/json`)

Connection definition updated

A connection definition is an uninitialized connection, authored per-model (in a model's `connections/` folder) and registered into the registry alongside components and relationships. It conforms to the connection schema; the dynamic, kind-specific shape is carried in `metadata`. The `model` association scopes the definition to its owning model.

Schema: `schema`

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/registry/connections/{connectionDefinitionId}

Delete a connection definition

Delete a specific connection definition from the registry.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/connections/{connectionDefinitionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/connections/{connectionDefinitionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionDefinitionId` | path | string (uuid) | Yes | Connection definition ID |

#### Responses

##### 204

Connection definition deleted

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Connection API Connections

### POST /api/environments/{environmentId}/connections/{connectionId}

Add connection to environment

Associate a connection with an environment

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}/connections/{connectionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}/connections/{connectionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Responses

##### 201

Connection added to environment

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/environments/{environmentId}/connections/{connectionId}

Remove connection from environment

Disassociate a connection from an environment

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}/connections/{connectionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}/connections/{connectionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Responses

##### 204

Connection removed from environment

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/connections

Get all connections

Returns a paginated list of connections for the authenticated user with filtering, sorting and pagination support. When `X-Current-Orgid` is also sent, it must name the same organization as the `orgId` query; a mismatch is refused with a 400 (the organization selector in docs/mcp-operation-contract.md). When `X-Current-Orgid` is omitted, a sent `orgId` query names the acting organization (subject to the live-membership rule) and does not have to equal a selected organization.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Page number |
| `pageSize` | query | integer | No | Number of items per page |
| `search` | query | string | No | Search term |
| `order` | query | string | No | Sort order |
| `orgId` | query | string (uuid) | No | Organization ID to scope the request. |
| `filter` | query | string | No | Filter connections (general filter string) |
| `kind` | query | array of string | No | Filter by connection kind (e.g., kubernetes, prometheus, grafana) |
| `status` | query | array of string | No | Filter by connection status |
| `type` | query | array of string | No | Filter by connection type |
| `name` | query | string | No | Filter by connection name (partial match supported) |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Paginated list of connections with summary information

Represents a page of connections with meta information about connections count

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connections` | array of object | Yes | List of connections on this page |
| `totalCount` | integer | Yes | Total number of connections on all pages |
| `page` | integer | Yes | Current page number |
| `pageSize` | integer | Yes | Number of elements per page |
| `statusSummary` | object | No | Aggregate count of connections grouped by status |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/integrations/connections

Register a new connection

Register a new connection with credentials. Meshery Cloud reserves the GitHub App connection's identity (name `GitHub App`, sub_type `git`): only its GitHub authorization flow creates that connection, so a request naming it is refused with a `409` MeshKit error that names the reserved GitHub App connection identity.

Every connection belongs to exactly one organization. The server assigns `organizationId` from the session (`X-Current-Orgid`, then the caller's selected organization) and does not accept it in the body. When the session names none, the server may use the caller's only organization (Meshery Cloud: the only live organization the caller belongs to, else the only one of those the caller owns); it must not guess between several, and answers 400 instead.

Desktop registration uses this shared operation, but kind `desktop` is implemented by Cloud: a server that does not support it rejects a `desktop` body with `400`. The heartbeat and deregistration routes are Cloud-only. A client desktop app install registers itself on every connect to Cloud, sign-in included, with kind `desktop`, type `platform`, sub_type `management`, status `connected`, and `metadata` matching `DesktopConnectionMetadata`. Servers implementing this contract must take the organization from the `X-Current-Orgid` header, refuse a `desktop` registration without it with `400`, and refuse a caller who is not a live member of that organization with `403`. They must deduplicate on (organization, owner, `metadata.installationId`): registering the same install again updates that connection and returns `200`, while a new connection returns `201`. A repeat registration carries the stored `metadata.platformSessions`, `metadata.platformSessionsReportedAt`, `metadata.chromeProfileMappings` and `metadata.chromeProfileMappingsReportedAt` forward from the stored row: it can neither set nor erase them. A `desktop` body whose metadata lacks `installationId` is refused with `400`. Installs on one computer share `metadata.computerId`, so a server can group them by computer. The kind names the connection type, never the product that runs on the machine.

A `desktop` registration whose `metadata.clientName` and `metadata.appVersion` fall below the server's minimum version for that client is refused with `426` and a `ClientUpgradeRequiredError` body; the connection, when it exists, is set to `maintenance`. Servers must link the API token that authenticated the registration to the connection (`metadata.tokenId`, server-written) and revoke that token when the connection is deregistered or deleted. When a later registration of the same connection authenticates with a different token, the server revokes the token previously linked to it. One sign-in can back one install's connections in several organizations, so a token is revoked only once no live connection of the same owner still links it: removing or superseding one organization's connection must not sign the install out of another. Registrations beyond the organization's device limit are accepted; the organization is flagged through the capabilities document's `session.deviceUsage` instead.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `X-Current-Orgid` | header | string (uuid) | No | Session organization. The server assigns `Connection.organizationId` from this header when it is present, and from the caller's selected organization when it is absent. Kind `desktop` requires the header: a desktop registration without it is refused with 400. |

#### Request body

Required, `application/json`.

Payload for creating or updating a connection. `organizationId` is not a client field. The server assigns it from the session organization.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialId` | string (uuid) | No | Associated credential ID |
| `credentialSecret` | object | No | Credential secret data |
| `id` | string (uuid) | No | Connection ID |
| `kind` | string | Yes | Connection kind |
| `metadata` | object | No | Connection metadata |
| `name` | string | Yes | Connection name |
| `status` | string | Yes | Connection status |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `subType` | string | Yes | Connection sub-type |
| `type` | string | Yes | Connection type |

#### Responses

##### 200 (`application/json`)

Existing desktop connection for this machine updated

Meshery Connections are managed and unmanaged resources that either through discovery or manual entry are tracked by Meshery. Learn more at https://docs.meshery.io/concepts/logical/connections

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Connection ID |
| `name` | string | Yes | Connection Name |
| `description` | string | No | Human-readable description of the connection and its purpose. |
| `url` | string (uri) | No | URL of the remote resource this connection points to (e.g. the Helm repository URL, the Kubernetes API server endpoint, the Grafana instance URL). |
| `credentialId` | string (uuid) | No | Associated Credential ID |
| `type` | string | Yes | Connection Type (platform, telemetry, collaboration) |
| `subType` | string | Yes | Connection Subtype (cloud, identity, metrics, chat, git, orchestration) |
| `kind` | string | Yes | Connection Kind (meshery, kubernetes, prometheus, grafana, gke, aws, azure, slack, github, desktop) |
| `modelReference` | object | No | Reference to the specific registered model to which the component belongs and from which model version, category, and other properties may be referenced. Learn more at https://docs.meshery.io/concepts/models |
| `connectionSchema` | object | No | Schema for the connection |
| `credentialSchema` | object | No | Schema for the credential Associated with the connection |
| `metadata` | object | No | Additional connection metadata |
| `status` | string | Yes | Connection Status |
| `owner` | string (uuid) | No | User ID who owns this connection |
| `createdAt` | string (date-time) | No | Timestamp when the connection was created. |
| `updatedAt` | string (date-time) | No | Timestamp when the connection was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the connection was soft-deleted, if applicable. |
| `environments` | array of object | No | Associated environments for this connection |
| `schemaVersion` | string | Yes | Specifies the version of the schema used for the definition. |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status, along with a description of each transition. |
| `organizationId` | string (uuid) | Yes | The organization the connection belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization when that header is absent) when the connection is registered, and keeps it on later updates. Never accepted from clients on connection write payloads. Not marked readOnly: `RegistrantData` inlines this entity into registry registration requests, and readOnly there drops the connection field from the generated RTK client. A value sent on that inlined connection is ignored. With the owner and `metadata.installationId`, it is the deduplication key for `desktop` connections. |

##### 201 (`application/json`)

Connection registered

Meshery Connections are managed and unmanaged resources that either through discovery or manual entry are tracked by Meshery. Learn more at https://docs.meshery.io/concepts/logical/connections

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Connection ID |
| `name` | string | Yes | Connection Name |
| `description` | string | No | Human-readable description of the connection and its purpose. |
| `url` | string (uri) | No | URL of the remote resource this connection points to (e.g. the Helm repository URL, the Kubernetes API server endpoint, the Grafana instance URL). |
| `credentialId` | string (uuid) | No | Associated Credential ID |
| `type` | string | Yes | Connection Type (platform, telemetry, collaboration) |
| `subType` | string | Yes | Connection Subtype (cloud, identity, metrics, chat, git, orchestration) |
| `kind` | string | Yes | Connection Kind (meshery, kubernetes, prometheus, grafana, gke, aws, azure, slack, github, desktop) |
| `modelReference` | object | No | Reference to the specific registered model to which the component belongs and from which model version, category, and other properties may be referenced. Learn more at https://docs.meshery.io/concepts/models |
| `connectionSchema` | object | No | Schema for the connection |
| `credentialSchema` | object | No | Schema for the credential Associated with the connection |
| `metadata` | object | No | Additional connection metadata |
| `status` | string | Yes | Connection Status |
| `owner` | string (uuid) | No | User ID who owns this connection |
| `createdAt` | string (date-time) | No | Timestamp when the connection was created. |
| `updatedAt` | string (date-time) | No | Timestamp when the connection was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the connection was soft-deleted, if applicable. |
| `environments` | array of object | No | Associated environments for this connection |
| `schemaVersion` | string | Yes | Specifies the version of the schema used for the definition. |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status, along with a description of each transition. |
| `organizationId` | string (uuid) | Yes | The organization the connection belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization when that header is absent) when the connection is registered, and keeps it on later updates. Never accepted from clients on connection write payloads. Not marked readOnly: `RegistrantData` inlines this entity into registry registration requests, and readOnly there drops the connection field from the generated RTK client. A value sent on that inlined connection is ignored. With the owner and `metadata.installationId`, it is the deduplication key for `desktop` connections. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 409 (`application/json`)

Conflict

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 426 (`application/json`)

The client's version is below the provider's minimum for that client. The client must update before it can register or keep a connection alive; the body names the minimum and where to get an update.

Body of a 426 answer: a MeshKit error sentence plus the client's compatibility, so the client can show the minimum and where to update.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code allocated by the emitting service; not a stable part of this contract. |
| `compatibility` | object | Yes | Whether a client application's version meets the provider's minimum for that client. A client whose `compatible` is false must update before it registers or keeps a connection alive; the provider answers those calls with 426. A client the provider has no minimum for is compatible and has no `minimumVersion`. |
| `error` | string | Yes | The sentence the caller is shown. |

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/connections/kubernetes/{connectionId}/context

Get Kubernetes context

Get Kubernetes context for a specific connection

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/kubernetes/{connectionId}/context`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/kubernetes/{connectionId}/context`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Responses

##### 200 (`application/json`)

Kubernetes context

Paginated list of Kubernetes contexts.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `contexts` | array of object | Yes | Kubernetes contexts in this page. |
| `page` | integer | Yes | Zero-based page index returned in this response. |
| `pageSize` | integer | Yes | Maximum number of items returned on each page. |
| `totalCount` | integer | Yes | Total number of items across all pages. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/integrations/connections/meshery/{mesheryServerId}

Delete Meshery instance connection

Delete a Meshery server connection by server ID

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/meshery/{mesheryServerId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/meshery/{mesheryServerId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `mesheryServerId` | path | string (uuid) | Yes | Meshery server ID |

#### Responses

##### 204

Meshery connection deleted

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/integrations/connections/register

Drive the connection registration state machine

Dispatches a lifecycle event for an in-progress connection registration. With status `initialize`, responds with the registration bootstrap - the kind's connection (and credential, when one exists) registry component definitions plus a tracker `id` the client echoes on subsequent events. Every other status is forwarded to the tracked registration's state machine and the response body is empty.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/register`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/register`

#### Request body

Required, `application/json`.

Lifecycle event for the connection registration state machine (POST /api/integrations/connections/register). Unlike `ConnectionPayload`, only `kind` and `status` are always present: an `initialize` event carries just the kind, while `register` / `connect` events carry the connection details assembled so far.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialId` | string (uuid) | No | Existing credential to associate instead of a new secret. |
| `credentialSecret` | object | No | Credential secret material for the connection. |
| `id` | string (uuid) | No | Registration process tracker. Returned by the `initialize` bootstrap or minted client-side; echoed on every subsequent event for the same registration. |
| `kind` | string | Yes | Connection kind (e.g. `kubernetes`, `grafana`, `prometheus`). |
| `metadata` | object | No | Connection metadata gathered so far in the flow. |
| `model` | string | No | Registry model the connection's definition belongs to. |
| `name` | string | No | Connection name. |
| `skipCredentialVerification` | boolean | No | When true the server registers the connection without verifying the supplied credential first. |
| `status` | string | Yes | State-machine event to dispatch. `initialize` returns the registration bootstrap; every other event advances the tracked registration. `not found` is the machine's literal event name. |
| `subType` | string | No | Connection sub-type. |
| `type` | string | No | Connection type. |

#### Responses

##### 200 (`application/json`)

Registration bootstrap for status `initialize`; empty body for every other status.

Response to an `initialize` registration event: the registry component definitions describing the kind's connection and credential, plus the tracker id for the registration process. Component definitions carry their RJSF form schema as a JSON-encoded string under `schema`.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connection` | object | Yes | Registry component definition (`{Kind}Connection`) describing the connection, including its JSON-encoded `schema`. |
| `credential` | object | No | Registry component definition (`{Kind}Credential`) describing the credential, including its JSON-encoded `schema`. Absent when the kind defines no credential component. |
| `id` | string (uuid) | Yes | Registration process tracker to echo on subsequent events. |

##### 400

Malformed payload, or no connection component is registered for the requested kind.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Failed to resolve the provider token, or to initialize / signal the registration state machine.

### DELETE /api/integrations/connections/register/{registrationId}

Cancel a connection registration

Discards the in-progress registration state machine tracked by `registrationId`. Nothing is persisted for the abandoned process. Idempotent: unknown ids are ignored.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/register/{registrationId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/register/{registrationId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `registrationId` | path | string (uuid) | Yes | Registration process tracker id to discard. |

#### Responses

##### 204

Registration process discarded.

##### 400

registrationId is not a valid UUID.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/connections/{connectionId}

Get connection by ID

Returns a specific connection by its ID

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Responses

##### 200 (`application/json`)

Connection details

Meshery Connections are managed and unmanaged resources that either through discovery or manual entry are tracked by Meshery. Learn more at https://docs.meshery.io/concepts/logical/connections

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Connection ID |
| `name` | string | Yes | Connection Name |
| `description` | string | No | Human-readable description of the connection and its purpose. |
| `url` | string (uri) | No | URL of the remote resource this connection points to (e.g. the Helm repository URL, the Kubernetes API server endpoint, the Grafana instance URL). |
| `credentialId` | string (uuid) | No | Associated Credential ID |
| `type` | string | Yes | Connection Type (platform, telemetry, collaboration) |
| `subType` | string | Yes | Connection Subtype (cloud, identity, metrics, chat, git, orchestration) |
| `kind` | string | Yes | Connection Kind (meshery, kubernetes, prometheus, grafana, gke, aws, azure, slack, github, desktop) |
| `modelReference` | object | No | Reference to the specific registered model to which the component belongs and from which model version, category, and other properties may be referenced. Learn more at https://docs.meshery.io/concepts/models |
| `connectionSchema` | object | No | Schema for the connection |
| `credentialSchema` | object | No | Schema for the credential Associated with the connection |
| `metadata` | object | No | Additional connection metadata |
| `status` | string | Yes | Connection Status |
| `owner` | string (uuid) | No | User ID who owns this connection |
| `createdAt` | string (date-time) | No | Timestamp when the connection was created. |
| `updatedAt` | string (date-time) | No | Timestamp when the connection was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the connection was soft-deleted, if applicable. |
| `environments` | array of object | No | Associated environments for this connection |
| `schemaVersion` | string | Yes | Specifies the version of the schema used for the definition. |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status, along with a description of each transition. |
| `organizationId` | string (uuid) | Yes | The organization the connection belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization when that header is absent) when the connection is registered, and keeps it on later updates. Never accepted from clients on connection write payloads. Not marked readOnly: `RegistrantData` inlines this entity into registry registration requests, and readOnly there drops the connection field from the generated RTK client. A value sent on that inlined connection is ignored. With the owner and `metadata.installationId`, it is the deduplication key for `desktop` connections. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/integrations/connections/{connectionId}

Update a connection

Update an existing connection. Meshery Cloud refuses, with a `409` MeshKit error naming the reserved identity, an edit that would give a connection the GitHub App connection's identity (name `GitHub App`, sub_type `git`). On the GitHub App connection itself, the server-written metadata keys `installations`, `installationId` and `installationsVerifiedAt` are carried forward from the stored row: a client edit can neither set nor erase them (other metadata keys are written as sent). Their shape is `GithubConnectionMetadata` in the v1beta3 `github` construct. On a `desktop` connection the server-written metadata keys `tokenId`, `lastSeenAt`, `platformSessions`, `platformSessionsReportedAt`, `chromeProfileMappings` and `chromeProfileMappingsReportedAt` are likewise carried forward from the stored row: an edit can neither set nor erase them, so a report can only be written through `reportDesktopPlatformSessions` or `reportDesktopChromeProfileMappings`. `organizationId` is not in the body. The server keeps the organization assigned at registration.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Request body

Required, `application/json`.

Payload for creating or updating a connection. `organizationId` is not a client field. The server assigns it from the session organization.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `credentialId` | string (uuid) | No | Associated credential ID |
| `credentialSecret` | object | No | Credential secret data |
| `id` | string (uuid) | No | Connection ID |
| `kind` | string | Yes | Connection kind |
| `metadata` | object | No | Connection metadata |
| `name` | string | Yes | Connection name |
| `status` | string | Yes | Connection status |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `subType` | string | Yes | Connection sub-type |
| `type` | string | Yes | Connection type |

#### Responses

##### 200 (`application/json`)

Connection updated

Meshery Connections are managed and unmanaged resources that either through discovery or manual entry are tracked by Meshery. Learn more at https://docs.meshery.io/concepts/logical/connections

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Connection ID |
| `name` | string | Yes | Connection Name |
| `description` | string | No | Human-readable description of the connection and its purpose. |
| `url` | string (uri) | No | URL of the remote resource this connection points to (e.g. the Helm repository URL, the Kubernetes API server endpoint, the Grafana instance URL). |
| `credentialId` | string (uuid) | No | Associated Credential ID |
| `type` | string | Yes | Connection Type (platform, telemetry, collaboration) |
| `subType` | string | Yes | Connection Subtype (cloud, identity, metrics, chat, git, orchestration) |
| `kind` | string | Yes | Connection Kind (meshery, kubernetes, prometheus, grafana, gke, aws, azure, slack, github, desktop) |
| `modelReference` | object | No | Reference to the specific registered model to which the component belongs and from which model version, category, and other properties may be referenced. Learn more at https://docs.meshery.io/concepts/models |
| `connectionSchema` | object | No | Schema for the connection |
| `credentialSchema` | object | No | Schema for the credential Associated with the connection |
| `metadata` | object | No | Additional connection metadata |
| `status` | string | Yes | Connection Status |
| `owner` | string (uuid) | No | User ID who owns this connection |
| `createdAt` | string (date-time) | No | Timestamp when the connection was created. |
| `updatedAt` | string (date-time) | No | Timestamp when the connection was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the connection was soft-deleted, if applicable. |
| `environments` | array of object | No | Associated environments for this connection |
| `schemaVersion` | string | Yes | Specifies the version of the schema used for the definition. |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status, along with a description of each transition. |
| `organizationId` | string (uuid) | Yes | The organization the connection belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization when that header is absent) when the connection is registered, and keeps it on later updates. Never accepted from clients on connection write payloads. Not marked readOnly: `RegistrantData` inlines this entity into registry registration requests, and readOnly there drops the connection field from the generated RTK client. A value sent on that inlined connection is ignored. With the owner and `metadata.installationId`, it is the deduplication key for `desktop` connections. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409 (`application/json`)

Conflict

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/integrations/connections/{connectionId}

Delete a connection

Delete a specific connection. Deleting a connection that has a `metadata.tokenId` revokes that token, unless another live connection of the same owner still links it.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Responses

##### 204

Connection deleted

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/integrations/connections/{connectionId}/actions

Perform an action on a connection

Perform a side-effecting operation on a connection (as opposed to a field update via PUT). The action is selected by the `action` discriminator in the request body. Currently supports switching the MeshSync deployment mode for a kubernetes connection, which redeploys MeshSync (operator vs embedded) for the connection's cluster; the server owns the connection metadata merge so callers only send the intent.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/actions`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/actions`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | Connection ID |

#### Request body

Required, `application/json`.

A side-effecting operation to perform on a connection via POST /api/integrations/connections/{connectionId}/actions. The `action` field selects the operation; operation-specific fields carry its parameters. Unlike PUT (which updates resource fields), the server owns any resulting metadata merge and cluster-side effects.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | Yes | The operation to perform on the connection. |
| `mode` | string | No | Target MeshSync deployment mode. Required when `action` is `setMeshsyncMode`; the server redeploys MeshSync (operator vs embedded) for the connection's cluster. |

#### Responses

##### 200 (`application/json`)

The updated connection after the action was applied.

Meshery Connections are managed and unmanaged resources that either through discovery or manual entry are tracked by Meshery. Learn more at https://docs.meshery.io/concepts/logical/connections

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Connection ID |
| `name` | string | Yes | Connection Name |
| `description` | string | No | Human-readable description of the connection and its purpose. |
| `url` | string (uri) | No | URL of the remote resource this connection points to (e.g. the Helm repository URL, the Kubernetes API server endpoint, the Grafana instance URL). |
| `credentialId` | string (uuid) | No | Associated Credential ID |
| `type` | string | Yes | Connection Type (platform, telemetry, collaboration) |
| `subType` | string | Yes | Connection Subtype (cloud, identity, metrics, chat, git, orchestration) |
| `kind` | string | Yes | Connection Kind (meshery, kubernetes, prometheus, grafana, gke, aws, azure, slack, github, desktop) |
| `modelReference` | object | No | Reference to the specific registered model to which the component belongs and from which model version, category, and other properties may be referenced. Learn more at https://docs.meshery.io/concepts/models |
| `connectionSchema` | object | No | Schema for the connection |
| `credentialSchema` | object | No | Schema for the credential Associated with the connection |
| `metadata` | object | No | Additional connection metadata |
| `status` | string | Yes | Connection Status |
| `owner` | string (uuid) | No | User ID who owns this connection |
| `createdAt` | string (date-time) | No | Timestamp when the connection was created. |
| `updatedAt` | string (date-time) | No | Timestamp when the connection was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the connection was soft-deleted, if applicable. |
| `environments` | array of object | No | Associated environments for this connection |
| `schemaVersion` | string | Yes | Specifies the version of the schema used for the definition. |
| `styles` | object | No | Visualization styles for the connection, including svgColor and svgWhite used for UI representation. |
| `transitionMap` | object | No | Map describing the connection state machine. Each key is a current connection status and its value is the list of states the connection may transition to from that status, along with a description of each transition. |
| `organizationId` | string (uuid) | Yes | The organization the connection belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization when that header is absent) when the connection is registered, and keeps it on later updates. Never accepted from clients on connection write payloads. Not marked readOnly: `RegistrantData` inlines this entity into registry registration requests, and readOnly there drops the connection field from the generated RTK client. A value sent on that inlined connection is ignored. With the owner and `metadata.installationId`, it is the deduplication key for `desktop` connections. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Console

Interactive terminal and log consoles against a connection's resources.

### GET /api/integrations/connections/{connectionId}/console/capabilities

Report which console kinds a resource supports

Resolve what the connection's console driver can do with the addressed resource, against live state rather than a static table: whether a resource admits a terminal generally depends on its current status. Used by a client to decide whether to offer a terminal or a log tail before opening a socket, and which containers the user may choose between.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/console/capabilities`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/console/capabilities`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | The connection whose resources the console addresses. |
| `resource` | query | string | Yes | The driver-specific resource type, e.g. `pod` for a kubernetes connection. |
| `name` | query | string | Yes | The resource's name within its scope. |
| `namespace` | query | string | No | The resource's parent scope, where it has one. Required for namespaced Kubernetes resources. |
| `container` | query | string | No | A sub-target within the resource, e.g. a container within a pod. The driver's default sub-target is used when omitted. |

#### Responses

##### 200 (`application/json`)

The console kinds the target admits.

What a driver can do with one specific target. Resolved against live state rather than a static table, because whether a target admits a terminal generally depends on its current status.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `containers` | array of string | No | The addressable sub-targets, if the resource has any. |
| `defaultContainer` | string | No | The sub-target used when ConsoleTarget.container is empty. |
| `logs` | boolean | Yes | Whether a log stream can be opened. |
| `reason` | string | No | Explains, for a human, why an unsupported console kind is unsupported — e.g. that the pod is not running. |
| `terminal` | boolean | Yes | Whether an interactive terminal can be opened. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/connections/{connectionId}/console/logs

Stream a resource's logs over a WebSocket

Upgrade to a WebSocket carrying the target resource's log output. With `follow=true` the socket stays open until the client leaves; otherwise it closes once the available history has been sent. Consume with a native WebSocket client, not a generated RTK hook.
The stream parameters below are fixed when the remote log stream is created and cannot be renegotiated on a live socket: changing any of them means opening a new console.
See ConsoleControlMessage for the frame protocol.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/console/logs`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/console/logs`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | The connection whose resources the console addresses. |
| `resource` | query | string | Yes | The driver-specific resource type, e.g. `pod` for a kubernetes connection. |
| `name` | query | string | Yes | The resource's name within its scope. |
| `namespace` | query | string | No | The resource's parent scope, where it has one. Required for namespaced Kubernetes resources. |
| `container` | query | string | No | A sub-target within the resource, e.g. a container within a pod. The driver's default sub-target is used when omitted. |
| `follow` | query | boolean | No | Keep the stream open and append new output as it is produced. |
| `previous` | query | boolean | No | Return the logs of the target's prior instance, if any. |
| `timestamps` | query | boolean | No | Prefix each line with an RFC 3339 timestamp. |
| `tailLines` | query | integer (int64) | No | Cap how many lines of history are replayed before following. Omit for no limit. |
| `sinceSeconds` | query | integer (int64) | No | Bound history to output produced within the last N seconds. Omit for no bound; a value of 0 is treated as omitted. |

#### Responses

##### 101

Switching Protocols. The connection becomes a console WebSocket speaking the frame protocol on ConsoleControlMessage.

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403

The WebSocket handshake carried an Origin that is neither the server's own nor in its configured allow-list.

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 429

The user already holds the maximum number of concurrent consoles.

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/connections/{connectionId}/console/terminal

Open an interactive terminal over a WebSocket

Upgrade to a WebSocket carrying an interactive, TTY-backed shell in the target resource. Consume with a native WebSocket client, not a generated RTK hook.
Everything that can fail with a useful HTTP status — an unknown target, an unsupported console kind, an exhausted per-user console budget — is settled before the upgrade, so those failures arrive as ordinary HTTP responses rather than as a socket that opens and immediately closes. The handshake enforces a same-origin check: it is authenticated by an ambient session cookie, so accepting any Origin would let any page the user visits open a shell as them.
The console runs with the requesting user's own credential, so the target's native authorization (Kubernetes RBAC, for a kubernetes connection) governs it unchanged.
See ConsoleControlMessage for the frame protocol.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/console/terminal`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/console/terminal`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | path | string (uuid) | Yes | The connection whose resources the console addresses. |
| `resource` | query | string | Yes | The driver-specific resource type, e.g. `pod` for a kubernetes connection. |
| `name` | query | string | Yes | The resource's name within its scope. |
| `namespace` | query | string | No | The resource's parent scope, where it has one. Required for namespaced Kubernetes resources. |
| `container` | query | string | No | A sub-target within the resource, e.g. a container within a pod. The driver's default sub-target is used when omitted. |
| `command` | query | array of string | No | The argv to execute, one query parameter per element. When omitted the driver picks a sensible interactive shell for the target. |

#### Responses

##### 101

Switching Protocols. The connection becomes a console WebSocket speaking the frame protocol on ConsoleControlMessage.

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403

The WebSocket handshake carried an Origin that is neither the server's own nor in its configured allow-list.

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 429

The user already holds the maximum number of concurrent consoles.

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Credential

Operations related to integration credentials

### GET /api/integrations/credentials

Get credentials

Lists the caller's own credentials in the acting organization (credentials designated for it via orgOwner, or used by the owner's own live connection in it) plus credentials linked to no organization. The acting organization is X-Current-Orgid, else the caller's selected organization, else the only qualifying one. When several organizations qualify and none is named, the response is 409 with choices. When none qualifies, the response is 403. When the named organization is one the caller is not a live member of, the response is 404, the same as an unknown organization.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/credentials`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/credentials`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Credentials response

A paginated list of credentials.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `credentials` | array of object | Yes | The credentials returned on the current page. |
| `totalCount` | integer | Yes | Total number of credentials across all pages. |
| `page` | integer | Yes | Current page number (zero-based). |
| `pageSize` | integer | Yes | Number of credentials per page. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/integrations/credentials

Save credential

Saves a new credential for the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/credentials`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/credentials`

#### Request body

Required, `application/json`.

Payload for creating or updating a credential.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | No | Existing credential ID for updates; omit on create. |
| `name` | string | Yes | Human-readable name for the credential. |
| `userId` | string (uuid) | No | UUID of the user who owns this credential. |
| `orgOwner` | string (uuid) | No | UUID of the organization to designate as the owner of this credential. A caller may supply this field; the server authorizes it against the authenticated principal and rejects the request when that principal may not write for the named organization. |
| `type` | string | Yes | Credential type (e.g. token, basic, AWS). |
| `secret` | object | No | Key-value pairs containing the sensitive credential data. |

#### Responses

##### 201 (`application/json`)

Credential saved

Meshery Credentials store sensitive information such as API keys, tokens, and passwords used by connections to external systems.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the credential. |
| `name` | string | Yes | Human-readable name for the credential. |
| `userId` | string (uuid) | Yes | UUID of the user who owns this credential. |
| `orgOwner` | string (uuid) | No | UUID of the organization designated as the owner of this credential, for credentials that belong to a brand profile rather than to a person. Optional and independent of userId: userId continues to identify the user who created and owns the record, while orgOwner designates the organization the credential is for. |
| `type` | string | Yes | Credential type (e.g. token, basic, AWS). |
| `secret` | object | No | Key-value pairs containing the sensitive credential data. |
| `createdAt` | string (date-time) | Yes | Timestamp when the credential was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the credential was last updated. |
| `deletedAt` | string (date-time) | No | Timestamp when the credential was soft-deleted. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/integrations/credentials

Update credential

Updates an existing credential for the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/credentials`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/credentials`

#### Request body

Required, `application/json`.

Payload for creating or updating a credential.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | No | Existing credential ID for updates; omit on create. |
| `name` | string | Yes | Human-readable name for the credential. |
| `userId` | string (uuid) | No | UUID of the user who owns this credential. |
| `orgOwner` | string (uuid) | No | UUID of the organization to designate as the owner of this credential. A caller may supply this field; the server authorizes it against the authenticated principal and rejects the request when that principal may not write for the named organization. |
| `type` | string | Yes | Credential type (e.g. token, basic, AWS). |
| `secret` | object | No | Key-value pairs containing the sensitive credential data. |

#### Responses

##### 200 (`application/json`)

Credential updated

Meshery Credentials store sensitive information such as API keys, tokens, and passwords used by connections to external systems.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the credential. |
| `name` | string | Yes | Human-readable name for the credential. |
| `userId` | string (uuid) | Yes | UUID of the user who owns this credential. |
| `orgOwner` | string (uuid) | No | UUID of the organization designated as the owner of this credential, for credentials that belong to a brand profile rather than to a person. Optional and independent of userId: userId continues to identify the user who created and owns the record, while orgOwner designates the organization the credential is for. |
| `type` | string | Yes | Credential type (e.g. token, basic, AWS). |
| `secret` | object | No | Key-value pairs containing the sensitive credential data. |
| `createdAt` | string (date-time) | Yes | Timestamp when the credential was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the credential was last updated. |
| `deletedAt` | string (date-time) | No | Timestamp when the credential was soft-deleted. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/integrations/credentials

Delete credential

Deletes a credential belonging to the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/credentials`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/credentials`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `credentialId` | query | string (uuid) | Yes | Credential ID |

#### Responses

##### 204

Credential deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/integrations/credentials/{credentialId}

Get credential by ID

Retrieves a specific credential by its ID.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/credentials/{credentialId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/credentials/{credentialId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `credentialId` | path | string (uuid) | Yes | Credential ID |

#### Responses

##### 200 (`application/json`)

Credential response

Meshery Credentials store sensitive information such as API keys, tokens, and passwords used by connections to external systems.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the credential. |
| `name` | string | Yes | Human-readable name for the credential. |
| `userId` | string (uuid) | Yes | UUID of the user who owns this credential. |
| `orgOwner` | string (uuid) | No | UUID of the organization designated as the owner of this credential, for credentials that belong to a brand profile rather than to a person. Optional and independent of userId: userId continues to identify the user who created and owns the record, while orgOwner designates the organization the credential is for. |
| `type` | string | Yes | Credential type (e.g. token, basic, AWS). |
| `secret` | object | No | Key-value pairs containing the sensitive credential data. |
| `createdAt` | string (date-time) | Yes | Timestamp when the credential was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the credential was last updated. |
| `deletedAt` | string (date-time) | No | Timestamp when the credential was soft-deleted. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Design

Operations related to designs and infrastructure patterns

### POST /api/pattern/import

Import Design

- **Meshery Playground server URL:** `https://playground.meshery.io/api/pattern/import`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/pattern/import`

#### Request body

Required, `application/json`.

Body for POST /api/pattern/import. Consumed by the server as application/json. Exactly one of two variants must be supplied: a File Import carrying base64-encoded bytes plus a file name, or a URL Import naming a remote location the server will fetch. Sending both variants at once, or neither, is rejected with 400.

One of **File Import**

Upload a design file from the local system. Both `file` and `fileName` are required; the server uses the file name to identify the file type (Kubernetes Manifest, Helm Chart, Docker Compose, or Meshery Design).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | string (byte) | Yes | Base64-encoded file bytes. Supported formats: Kubernetes Manifests, Helm Charts, Docker Compose, and Meshery Designs. See [Import Designs Documentation](https://docs.meshery.io/guides/configuration-management/importing-designs#import-designs-using-meshery-ui) for details. |
| `fileName` | string | Yes | The name of the pattern file being imported. Include the extension (e.g. `design.yaml`), as the server uses it to identify the file type. |
| `name` | string | No | Provide a name for your design. This name will help you identify the design later. You can also change the name of your design after importing it. |

One of **URL Import**

Import a design by URL. The server will fetch the resource and derive the file type from the response.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | No | Provide a name for your design. This name will help you identify the design later. You can also change the name of your design after importing it. |
| `url` | string (uri) | Yes | A direct URL to a single file, for example: https://raw.github.com/your-design-file.yaml. Ensure the resource is in a supported format: Kubernetes Manifest, Helm Chart, Docker Compose, or Meshery Design. See [Import Designs Documentation](https://docs.meshery.io/guides/configuration-management/importing-designs#import-designs-using-meshery-ui) for details. |

#### Responses

##### 200 (`application/json`)

Successful import. The response body is a JSON array of the saved designs, not a message envelope. The import path saves exactly one design, so the array carries a single element and consumers read the imported design as the first element.

Designs persisted by the import, in the order they were saved. Always a single element on this path.

Array item fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `catalogData` | object | No | Catalog metadata attached to the design when published. |
| `cloneCount` | integer | No | Server-aggregated count of times this design has been cloned from the catalog. Server-managed and ignored on writes. |
| `createdAt` | string (date-time) | No | Timestamp of design creation. |
| `deploymentCount` | integer | No | Server-aggregated count of deployments originated from this design. Server-managed and ignored on writes. |
| `designType` | string \| null | No | Discriminator identifying the source format of the design body, persisted in the meshery_patterns table's `source_type` column (nullable; null for legacy rows imported before the column was introduced). For catalog listings the server may also project this field from the attached catalog metadata. Use this field to branch rendering between native Meshery designs and imported Helm charts, Kubernetes manifests, and Docker Compose files. |
| `downloadCount` | integer | No | Server-aggregated count of downloads of this design from the catalog. Server-managed and ignored on writes. |
| `id` | string (uuid) | No | Server-generated design ID. |
| `location` | object | No | Optional structured location metadata (branch, host, path, ...). For a design bound to a GitHub source the keys are those of DesignSourceLocation, including commitSha. |
| `name` | string | No | Human-readable design name. |
| `organizationId` | string (uuid) | Yes | The organization the design belongs to. The server sets it from the session organization (`X-Current-Orgid`, or the caller's selected organization) on create, including import. Never accepted from clients. A workspace this design is assigned to must belong to this same organization. |
| `patternFile` | string | No | Raw design body as it is persisted in the meshery_patterns table's `pattern_file` column. The wire form is the YAML/JSON string the server stores verbatim; consumers that need the structured form transcode at the boundary by parsing the string into a PatternFile (see #/components/schemas/PatternFile) and marshalling it back when they write. Keeping the wire shape as a string mirrors the column's actual representation and avoids forcing every consumer through the structured-vs- string union that the previous *PatternFile typing implied. |
| `shareCount` | integer | No | Server-aggregated count of share events for this design. Server-managed and ignored on writes. |
| `sourceContent` | string \| null (byte) | No | Raw bytes of the imported source artifact (Helm chart tarball, Kubernetes manifest, Docker Compose file, etc.) preserved in the meshery_patterns table's `source_content` column for non-Meshery-Design imports. Empty / null for native Meshery designs. Server-managed: populated by the import and upload handlers and scrubbed to null on most read responses, so clients should treat this as opaque base64-encoded bytes when it does appear on the wire. |
| `updatedAt` | string (date-time) | No | Timestamp of last design modification. |
| `user` | object \| null | No | Owning user record, joined inline by the catalog list/get handlers when shaping responses. Server-projected from the users table via the design's userId; not a column on the meshery_patterns table itself, so the generated Go field is tagged `db:"-"` to keep it out of ORM column scans. |
| `userId` | string (uuid) | No | Owning user ID. |
| `viewCount` | integer | No | Server-aggregated count of views on this design in the catalog. Present on list/catalog responses; server-managed and ignored on writes. |
| `visibility` | string | No | Visibility scope of the design — controls whether non-owners may read or list it. `private` is owner-only, `public` is readable by anyone in the org, and `published` is visible in the catalog. |

##### 400

Invalid request format

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error

## Environment

APIs for environments

### GET /api/environments

Get all environments

Gets the environments of the organization named by orgId. orgId is required: a request that omits it, or names a value that is not a UUID, is answered 400 and lists nothing.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `orgId` | query | string (uuid) | Yes | User's organization ID |
| `purpose` | query | string | No | Return only environments with this purpose; absent returns every purpose the caller may see. The filter only narrows the environments the caller can already list and grants no visibility - a caller who cannot see administrative environments receives an empty page for purpose=administrative. |

#### Responses

##### 200 (`application/json`)

Environments

Paginated list of environments.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `environments` | array of object | No | Environments associated with this resource. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/environments

Create an environment

Creates a new environment

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments`

#### Request body

Required, `application/json`.

Body for creating environment

Payload for creating or updating an environment. Carries only the client-settable fields. Server-owned fields are deliberately absent: `id`, `owner`, `createdAt`, `updatedAt` and `deletedAt` because the server assigns them. `purpose` is present but limited to the non-privileged values, because permission to create an environment must not confer the ability to designate it administrative. Limiting it here is a codegen guarantee rather than access control: the registrant connection inlines the full environment entity, so `purpose` still reaches the `registerRegistryComponent` and `registerRegistryRelationship` request types, and every consumer must refuse a privileged value on input whatever surface it arrives on. Do not widen `EnvironmentPayloadPurpose` to a privileged value - see https://github.com/meshery/schemas/blob/master/docs/environment-purpose-contract.md.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | No | An environment is a collection of resources, such as connections & credentials. Provide a detailed description to clarify the purpose of this environment and the types of resources it encompasses. You can modify the description at any time. Learn more about environments [here](https://docs.meshery.io/concepts/logical/environments). |
| `metadata` | object | No | Free-form settings stored with the environment. |
| `name` | string | Yes | An environment is a collection of resources. Provide a name that meaningfully represents these resources. You can change the name of the environment even after its creation. |
| `organizationId` | string (uuid) | Yes | Select an organization in which you want to create this new environment. Keep in mind that the organization cannot be changed after creation. |
| `purpose` | string | No | The purpose a client may give an environment on create or update: `user` (an ordinary environment). Profiles are not environments; they are their own construct at `/api/profiles`, assigned to workspaces. Omitted means `user` on create and unchanged on update. A server refuses any other value with 400, and never lets this field change an environment that already carries a privileged purpose. |

#### Responses

##### 201 (`application/json`)

Created environment

Environments allow you to logically group related Connections and their associated Credentials. Learn more at https://docs.meshery.io/concepts/logical/environments

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | ID |
| `schemaVersion` | string | Yes | Specifies the version of the schema to which the environment conforms. |
| `name` | string | Yes | Environment name |
| `description` | string | Yes | Environment description |
| `organizationId` | string (uuid) | Yes | Environment organization ID |
| `owner` | string (uuid) | No | Environment owner |
| `createdAt` | string (date-time) | No | Timestamp when the environment was created. |
| `metadata` | object | No | Additional metadata associated with the environment. |
| `updatedAt` | string (date-time) | No | Timestamp when the environment was last updated. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the environment was soft deleted. Null while the environment remains active. |
| `purpose` | string | No | What the environment exists for. `user` is an ordinary environment that people create to logically group Connections and their Credentials. `administrative` designates an environment the platform itself provisions to hold organization-level configuration, and which resolvers of that configuration therefore trust. Profiles are not environments: they are their own construct (`schemas/constructs/v1beta3/profile`, served at `/api/profiles` and assigned to workspaces under `/api/workspaces/{workspaceId}/profiles`). Absent means `user`. Nothing may read an unset or unrecognised value as administrative: test for the administrative value explicitly rather than for "not user", so the property fails closed. At most one live environment per organization may carry any single privileged purpose - `administrative`, and each privileged value a later version adds. Name those values explicitly wherever the rule is enforced, including the database index predicate: a "not `user`" test also matches the empty value that unmigrated rows and un-normalised writes read back as, which means ordinary. A resolver that selects an environment by purpose MUST fail closed when more than one live row matches: return an error rather than whichever row the database happened to return first. Privileged values are server-owned and never client-settable. `EnvironmentPayload`, which every environment POST and PUT requestBody references, accepts only the non-privileged value `user`, and the create-or-edit form has no field for it, so the environment create and update endpoints cannot designate an environment administrative. That restriction is a codegen guarantee, never access control: the registrant connection inlines the full environment entity, so `registerRegistryComponent` and `registerRegistryRelationship` do carry `purpose` in a request type and consumers MUST refuse it on input there too. Whatever surface a value arrives on, every consumer MUST assign this property only from server-side provisioning or a data migration. Permission to create an environment does not confer the ability to make one administrative. The database index that enforces the uniqueness invariant, the migration path for environments that are administrative by naming convention today, and each consumer's obligations are specified in https://github.com/meshery/schemas/blob/master/docs/environment-purpose-contract.md. |

Example response:

```json
{
  "createdAt": "0001-01-01T00:00:00Z",
  "deletedAt": null,
  "description": "Connections and credentials for the production cluster.",
  "id": "00000000-0000-0000-0000-000000000000",
  "metadata": {},
  "name": "Production Environment",
  "organizationId": "00000000-0000-0000-0000-000000000000",
  "owner": "00000000-0000-0000-0000-000000000000",
  "purpose": "user",
  "schemaVersion": "environments.meshery.io/v1beta3",
  "updatedAt": "0001-01-01T00:00:00Z"
}
```

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/environments/{environmentId}

Get environment by ID

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |
| `orgId` | query | string (uuid) | Yes | User's organization ID |

#### Responses

##### 200 (`application/json`)

Environment page

Paginated list of environments.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `environments` | array of object | No | Environments associated with this resource. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/environments/{environmentId}

Update an environment

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |

#### Request body

Required, `application/json`.

Body for creating environment

Payload for creating or updating an environment. Carries only the client-settable fields. Server-owned fields are deliberately absent: `id`, `owner`, `createdAt`, `updatedAt` and `deletedAt` because the server assigns them. `purpose` is present but limited to the non-privileged values, because permission to create an environment must not confer the ability to designate it administrative. Limiting it here is a codegen guarantee rather than access control: the registrant connection inlines the full environment entity, so `purpose` still reaches the `registerRegistryComponent` and `registerRegistryRelationship` request types, and every consumer must refuse a privileged value on input whatever surface it arrives on. Do not widen `EnvironmentPayloadPurpose` to a privileged value - see https://github.com/meshery/schemas/blob/master/docs/environment-purpose-contract.md.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | No | An environment is a collection of resources, such as connections & credentials. Provide a detailed description to clarify the purpose of this environment and the types of resources it encompasses. You can modify the description at any time. Learn more about environments [here](https://docs.meshery.io/concepts/logical/environments). |
| `metadata` | object | No | Free-form settings stored with the environment. |
| `name` | string | Yes | An environment is a collection of resources. Provide a name that meaningfully represents these resources. You can change the name of the environment even after its creation. |
| `organizationId` | string (uuid) | Yes | Select an organization in which you want to create this new environment. Keep in mind that the organization cannot be changed after creation. |
| `purpose` | string | No | The purpose a client may give an environment on create or update: `user` (an ordinary environment). Profiles are not environments; they are their own construct at `/api/profiles`, assigned to workspaces. Omitted means `user` on create and unchanged on update. A server refuses any other value with 400, and never lets this field change an environment that already carries a privileged purpose. |

#### Responses

##### 200 (`application/json`)

Environment page

Paginated list of environments.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `environments` | array of object | No | Environments associated with this resource. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/environments/{environmentId}

Delete an environment

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |

#### Responses

##### 204

Environment deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/environments/{environmentId}/connections

Get environment connections

- **Meshery Playground server URL:** `https://playground.meshery.io/api/environments/{environmentId}/connections`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/environments/{environmentId}/connections`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `environmentId` | path | string (uuid) | Yes | Environment ID |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used to scope the connection listing. |

#### Responses

##### 200 (`application/json`)

Environment connections

Paginated list of connections associated with an environment.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connections` | array of object | No | Connections associated with the environment, using the canonical Connection response schema. |
| `page` | integer | No | Current page number of the result set. |
| `pageSize` | integer | No | Number of items per page. |
| `totalCount` | integer | No | Total number of items available. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Evaluation

Operations related to design evaluation

### POST /api/registry/relationships/evaluate

Evaluate relationships in a design

Performs relationship evaluation on a given design, applying policies and updating components and relationships as needed. This `EvaluationResponse` contract is engine-agnostic: it is produced either by this server operation or by an equivalent in-browser WebAssembly engine implementing the same contract. See `docs/relationship-evaluation-engine-contract.md` for the authoritative engine contract, the in-browser engine surface, and the registry-independent hydration boundary.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/relationships/evaluate`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/relationships/evaluate`

#### Request body

Required, `application/json`.

Schema: `object`

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `design` | object | Yes | Designs are your primary tool for collaborative authorship of your infrastructure, workflow, and processes. |
| `options` | object | No | The options of the evaluationrequest. |

#### Responses

##### 200 (`application/json`)

Successful evaluation

Schema for the response of a relationship evaluation process in Meshery

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `actions` | array of object | Yes | The actions of the evaluationresponse. |
| `design` | object | Yes | The final evaluated design, including all updated components and relationships. This can be either the complete updated design or only a diff of changes. The version of the design will be automatically incremented if any modifications are made during the evaluation process. This field provides a comprehensive view of the design state after all relationship evaluations and policy applications have been completed. |
| `evaluationHash` | string | No | Hash of the input parameters and configuration used for this evaluation. Useful for identifying duplicate evaluations or caching results. |
| `schemaVersion` | string | Yes | Specifies the version of the schema to which the evaluation response conforms. |
| `timestamp` | string (date-time) | No | ISO 8601 formatted timestamp of when the evaluation was completed. |

##### 400

Bad request

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error

## Events

### POST /api/events

Create a new event

Records an event and answers 201 with it. A signed-in caller's event is stored in the organization the full order in docs/event-organization-contract.md resolves to, which starts with `X-Current-Orgid` (an organization the caller is a live member of, or any for a View All Organizations holder). The organization a public special token call gets is there too. A server MAY answer a legacy create, one carrying neither `correlationKey` nor `idempotencyKey`, with 200 and `Event-Disposition: created`, for compatibility with released Meshery Servers that treat any non-200 answer as failure. Clients accept any 2xx and read `Event-Disposition` rather than the status code to tell created from replayed.

**Retries (`idempotencyKey`).** The key is scoped to the caller's organization, which `X-Current-Orgid` can change, so a retry, an occurrence and a resolution must send the same explicit `X-Current-Orgid` value; without the header the later steps of the order decide, and their answer can change. When the payload carries an `idempotencyKey` the authenticated caller already used, nothing is recorded or changed and the answer is 200 with the event that key is bound to (`Event-Disposition: replayed`). This check runs first, so a retried create never counts an occurrence twice.

**Conditions (`correlationKey`).** A payload that carries a `correlationKey` reports an occurrence of an ongoing condition. A call that identifies no user records a new event and stores the correlation fields exactly as sent: no defaults are applied and no open event is matched, whether or not the payload carries `resolvedAt` (201, `Event-Disposition: created`). The open, increment and resolution rules below apply only to a call that identifies a user. A condition is open while its event has no `resolvedAt`, and that caller (organization and user, as for `idempotencyKey`) has at most one open event per key; the server enforces that atomically. The organization is part of that scope, so an occurrence or a resolution whose resolved organization differs from the open event's does not match it. A different header value keeps the scope when it resolves to the same organization, and changes it when it resolves to another. For a payload without `resolvedAt`: when that caller has an open event with the key, no event is recorded; that event's `occurrenceCount` grows by the payload's `occurrenceCount` (1 when omitted), its `lastSeenAt` becomes the later of its own and the payload's `lastSeenAt` (the time of receipt when omitted), and its `updatedAt` advances. The answer is 200 with it (`Event-Disposition: incremented`). Every other field keeps the value it was first recorded with. Otherwise a new event is recorded, which opens the condition: `occurrenceCount` defaults to 1, `firstSeenAt` to the payload's `firstSeenAt`, else its `lastSeenAt`, else the time of receipt, and `lastSeenAt` to the payload's `lastSeenAt`, else `firstSeenAt` (201, `Event-Disposition: created`).

**Resolution.** Only a call that identifies a user resolves. A producer closes a condition by creating an event with the condition's `correlationKey` and a `resolvedAt` time, after the condition clears. When that caller has an open event with the key, nothing new is recorded: that event gets the `resolvedAt`, its `severity` and `description` become the payload's when the payload carries them (an omitted field keeps the stored value) so the closed condition reads as cleared, its `lastSeenAt` becomes the later of its own and the payload's `lastSeenAt` (the time of receipt when omitted), and its `updatedAt` advances. The answer is 200 with the closed event (`Event-Disposition: resolved`). Every other field keeps the value it was recorded with, so `occurrenceCount` does not grow. When none is open, the payload is recorded as a new, already resolved event, using the opening defaults: `occurrenceCount` is the payload's (1 when omitted), and `firstSeenAt` and `lastSeenAt` are the payload's, else `resolvedAt` (201, `created`). Once closed, the next occurrence opens a new condition with a new event. Send a resolution only when the condition changes from present to cleared, never on every healthy check.

**Composition.** When a create that carries both keys does not replay, its `idempotencyKey` is bound to the event the create recorded, incremented or resolved, so a retry answers 200 with that event and changes nothing. Deduplication a server applies on its own, without a client key, must not swallow an occurrence of an event that carries a `correlationKey`. A call that identifies a user counts the occurrence; a call that identifies no user is recorded as a new event with the correlation fields stored exactly as sent. Whether a counted occurrence notifies anyone again is the reader's policy, not this operation's. See docs/event-correlation-contract.md.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/events`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `X-Current-Orgid` | header | string | No | Organization the created event is stored in, by ID (a UUID), for a signed-in caller who is a live member of it. A header naming an organization the caller is not in is not refused and gives no organization; an empty or malformed value counts as no header. A holder of View All Organizations may name any organization. `all` is accepted only from that holder on the canonical host, and then stores the event in the organization its own fields resolve to, even over the caller's selection. The public special token's requests ignore the header. The full order is in docs/event-organization-contract.md. This create never answers 404 or 409 over the organization, so a mistyped or stale ID is detectable only in the returned `organizationId`, which a signed-in caller's create answers. A public special token call may get no body (see the create's 200 response), so it cannot read it back. |

#### Request body

Required, `application/json`.

Payload for creating a new event. If visibility is absent, the event is private.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | No | The action of the event. |
| `category` | string | No | The category of the event. |
| `correlationKey` | string | No | Optional key naming the ongoing condition this event reports, so repeated occurrences count on one open event instead of recording one each (see createEvent). Name the condition, not the occurrence, and qualify it by the emitting source and component plus the subject, for example `meshery-server/k8s-connection/<connectionId>/unreachable`. Never use an error code alone: codes are scoped to the component that owns them. Unlike `idempotencyKey`, which makes one create safe to retry, this key spans many creates. |
| `description` | string | No | Description of the event. |
| `firstSeenAt` | string (date-time) | No | When the producer first saw the occurrences this create reports. A call that identifies no user stores this value exactly as sent. For a call that identifies a user, omitted while opening a condition means `lastSeenAt`, or the time of receipt, and omitted on a resolving create that inserts an already resolved event means `resolvedAt`. Stored when that create opens a condition or inserts one already resolved; a close of an open condition keeps the stored time. |
| `idempotencyKey` | string | No | Optional client-chosen key that makes recording this event safe to retry. Keys are scoped to the authenticated caller (organization and user), never to the client-settable `owner` field, so `owner` may be omitted without affecting deduplication. The first event a caller records with a key is kept, and a later create with the same key records nothing and answers 200 with that event, whatever the rest of the payload says. Use a value that names the occurrence, for example a run id, so a client replaying a local queue after a timeout never records a duplicate. Omit it for events that need no deduplication. |
| `lastSeenAt` | string (date-time) | No | When the producer last saw the occurrences this create reports. A call that identifies no user stores this value exactly as sent. For a call that identifies a user, omitted while opening a condition means `firstSeenAt`; omitted while counting an open condition, or while closing one, means the time of receipt; and omitted on a resolving create that inserts an already resolved event means `resolvedAt`. |
| `occurrenceCount` | integer | No | Number of occurrences this create reports, for a producer that counted repeats locally before sending. A create without a `correlationKey`, and a call that identifies no user, stores this value exactly as sent, including when it is omitted. For a call that identifies a user and carries a `correlationKey`, omitted means 1. An opening create stores that count, counting an open condition adds it, and an already-resolved insert stores it. A resolving create on that open event does not add it. |
| `owner` | string (uuid) | No | UUID of the user associated with the event. |
| `parentId` | string | No | W3C Trace Context `parent-id` (16 lowercase hex digits, not all zeros): the span of the sub-operation that emitted the event, so the events of one operation form its tree. Minted by the client with `traceId`, never by the server. |
| `resolvedAt` | string (date-time) | No | When the condition named by `correlationKey` cleared. A call that identifies no user stores this value exactly as sent and does not match an open event. For a call that identifies a user, a create that carries it is a resolution: it closes that caller's open event with that key, copying this payload's `severity` and `description` onto the event when this payload carries them (an omitted field keeps the stored value) and setting `lastSeenAt` to the later of the stored time and this payload's `lastSeenAt` (the time of receipt when omitted), so the closed condition reads as cleared and the next occurrence opens a new condition (see createEvent). Give the resolution a severity and description that say what cleared, for example severity `success` and `Connection to cluster prod-1 restored`, under the condition's category. |
| `severity` | string | No | Event level. MeshKit's producers set one of `emergency`, `alert`, `critical`, `error`, `warning`, `informational`, `debug` or `success`. The set is not closed on the wire - the event write APIs persist the value they are given - so consumers must tolerate other values. |
| `source` | string (uri-reference) | No | Which surface emitted the event, as a CloudEvents-compatible `source` (a URI reference): `meshery-server`, `meshery-ui`, `mesheryctl`, `meshery-adapter-<name>` (for example `meshery-adapter-istio`), `layer5-cloud`, or another client's name. `systemId` says which instance; `source` says which kind of client, so a failure a person caused in the UI is told apart from the same failure from the CLI. An open set: a new surface needs no schema change. |
| `specversion` | string | No | The CloudEvents specification version the event's `source`, `type` and `id` are compatible with, when the producer sets them as CloudEvents attributes. A Meshery event is CloudEvents compatible; it is not a CloudEvent. |
| `traceId` | string | No | W3C Trace Context `trace-id` (32 lowercase hex digits, not all zeros) of the user-level operation the event belongs to, so the event joins the OpenTelemetry trace that operation recorded. The client that starts the operation mints it, and every event of the operation and its sub-operations carries it; the server never mints one at persist time. |
| `type` | string | No | CloudEvents-compatible `type`: a reverse-DNS name of the kind of occurrence, for example `io.meshery.user.signup`. It does not replace `category` and `action`, which stay two free strings; `type` is for CloudEvents-aware consumers. |
| `visibility` | string | No | Who can see the event. `private` is the default; clients may set `public` for events eligible for the unauthenticated feed. |

#### Responses

##### 200 (`application/json`)

The event the create resolved to. When no new event was recorded, that is the one already recorded under this caller's `idempotencyKey` (`replayed`, unchanged) or, for a call that identifies a user, the open event of this `correlationKey` with the occurrence counted (`incremented`), or that event closed by the payload's `resolvedAt`, with its `severity` and `description` replaced by the payload's when the payload carries them (an omitted field keeps the stored value) and its `lastSeenAt` brought forward (`resolved`). A call that identifies no user records a new event instead, with the correlation fields stored exactly as sent. A server MAY also answer a legacy create, one carrying neither `correlationKey` nor `idempotencyKey`, with 200 and `Event-Disposition: created`, returning the event it just recorded, for compatibility with released Meshery Servers that treat any non-200 answer as failure. Clients accept any 2xx and read `Event-Disposition` rather than the status code to tell created from replayed. A server MAY answer a public special token call with 200 and no body, whichever keys it carries; that call then cannot read back the organization its event was stored in.

One recorded event (an `event_trackers` row) in the wire form MeshKit's `models/events.Event` serializes. Meshery Cloud returns these, for example, as the per-path failure records of a GitHub repository import (`importGithubRepository`, `errors`). Unlike EventResult, it carries no joined user profile fields.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `actedUpon` | string (uuid) | Yes | ID of the entity on which the event was performed. |
| `action` | string | Yes | Action taken on the resource, for example `import`. |
| `category` | string | Yes | Resource kind the operation was invoked on, for example `pattern`. |
| `createdAt` | string (date-time) | Yes | Timestamp when the event was recorded. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the event was soft-deleted; omitted when it was not. |
| `description` | string | Yes | Human-readable summary of what happened. |
| `id` | string (uuid) | Yes | Event ID. |
| `metadata` | object \| null | Yes | Event-specific details; the structure varies by event kind. `null` when the producer attached none. It stays a free-form map; design events fill it with a named shape: RelationshipEvaluationEventMetadata (category `relationship`, action `evaluation`), DesignValidationEventMetadata (category `pattern`, actions `validate`, `deploy`, `undeploy`, `dry-run`) and DesignSavedEventMetadata (category `pattern`, actions `create`, `update`); ScheduleCompletedEventMetadata (category `schedule`, action `completed`); DesignEventIdentity names the design. Never put design contents into event metadata - no `designFile`, `patternFile`, `components`, `relationships`, `trace`, `evaluationResponse`, the raw `summary` or `validationResult`. Meshery Server applies a 16 KB guard that drops oversized metadata down to the identity fields (`designId`, `designName`, `designVersion`, `designLink`, `viewLink`). On an error event, `metadata.error` holds only the MeshKit error, never the design or the request that failed: an EventError (the error's code, rendered descriptions, the causes and remediations that apply, `matchedCauses` and instance `details`; docs/error-definition-contract.md), except that a design validation event whose operation did not complete (`status` `error`) carries it as a DesignEventOperationError. Rows recorded before EventError carry MeshKit's Go field names instead (`Code`, `Severity` as a number, `ShortDescription`, `LongDescription`, `ProbableCause` and `SuggestedRemediation` as lists); readers fall back to those keys when `code` is absent and treat their flat lists as unpaired. Older Meshery Cloud rows may carry the legacy `design_name` and `view_link` keys; readers should fall back to them when `designName` and `viewLink` are absent. `metadata.actors` is an optional list of EventActor entries naming the participants shown for the event; readers that find none fall back to `owner` (person) and `systemId` (system). |
| `operationId` | string (uuid) | Yes | ID correlating the events one operation emitted. |
| `owner` | string (uuid) | No | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `organizationId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `severity` | string | Yes | Event level. MeshKit's producers set one of `emergency`, `alert`, `critical`, `error`, `warning`, `informational`, `debug` or `success`. The set is not closed on the wire - the event write APIs persist the value they are given - so consumers must tolerate other values. |
| `status` | string | Yes | Read state of the event. MeshKit records new events as `unread`, and acknowledged ones become `read`; the event status APIs persist any value they are given, so consumers must tolerate other values. |
| `systemId` | string (uuid) | Yes | ID of the system instance that emitted the event. A Meshery Server sends its server instance ID; an event the provider emits itself carries the nil UUID. A client that registered a connection for its machine (for example a desktop client) sets its connection ID, so an event that records a run names the computer that ran it and can be joined to the claim it released (`Claim.outcomeEventId`) and to the connection (`connections.id`). The value is asserted by the sender and is not checked against the caller's connections. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the event was last updated. |
| `visibility` | string | Yes | Who can see the event. Defaults to `private`. |
| `correlationKey` | string | No | Key of the ongoing condition the event records (see EventPayload.correlationKey and createEvent); omitted for an event that reports no condition. |
| `occurrenceCount` | integer | No | How many occurrences of the condition this event counts. A create without a `correlationKey`, and a call that identifies no user, stores the payload's value exactly as sent, so an omitted count stays omitted. For a call that identifies a user and carries a `correlationKey`, an opening create or a resolving create inserted already resolved stores the payload's `occurrenceCount` (1 when omitted). Later creates that do not resolve add their count. A resolving create on the open event does not add to it. |
| `firstSeenAt` | string (date-time) | No | When the condition's first counted occurrence was seen. A call that identifies no user stores the payload's value exactly as sent. For a call that identifies a user, an opening create stores the payload's `firstSeenAt`, else its `lastSeenAt`, else the time of receipt. An already-resolved insert stores the payload's `firstSeenAt`, else `resolvedAt`. A close keeps the stored time. Omitted when the payload omitted it and the create applied no default. |
| `lastSeenAt` | string (date-time) | No | When the condition was last seen. A call that identifies no user stores the payload's value exactly as sent. For a call that identifies a user, an opening create stores the payload's `lastSeenAt`, else `firstSeenAt`. An already-resolved insert stores the payload's `lastSeenAt`, else `resolvedAt`. Counting an occurrence, or closing one, brings the stored time forward. Omitted when the payload omitted it and the create applied no default. |
| `resolvedAt` | string (date-time) | No | When the condition cleared. A call that identifies no user stores the payload's value exactly as sent and does not close another event. For a call that identifies a user it is omitted while the condition is open, and set by a resolution (see createEvent), which also replaces `severity` and `description` with the payload's when the payload carries them (an omitted field keeps the stored value) and brings `lastSeenAt` forward, after which a new occurrence opens a new event. |
| `source` | string (uri-reference) | No | Which surface emitted the event (CloudEvents-compatible `source`), for example `meshery-server`, `meshery-ui`, `mesheryctl` or `meshery-adapter-istio`; see EventPayload.source. Omitted when the producer did not say. |
| `type` | string | No | CloudEvents-compatible `type`, for example `io.meshery.user.signup`; see EventPayload.type. `category` and `action` stay the event's classification. |
| `specversion` | string | No | The CloudEvents specification version the event is compatible with; see EventPayload.specversion. |
| `traceId` | string | No | W3C Trace Context `trace-id` of the operation the event belongs to, as its client minted it; see EventPayload.traceId. |
| `parentId` | string | No | W3C Trace Context `parent-id` of the sub-operation that emitted the event; see EventPayload.parentId. |

##### 201 (`application/json`)

A new event was recorded (`Event-Disposition: created`). A call that identifies no user stores the correlation fields exactly as sent. For a call that identifies a user and carries a `correlationKey`, the event opens a condition, or records one already resolved when the payload carries `resolvedAt`. An already resolved insert uses `occurrenceCount` 1 when omitted, and `firstSeenAt` and `lastSeenAt` from the payload, else `resolvedAt`.

One recorded event (an `event_trackers` row) in the wire form MeshKit's `models/events.Event` serializes. Meshery Cloud returns these, for example, as the per-path failure records of a GitHub repository import (`importGithubRepository`, `errors`). Unlike EventResult, it carries no joined user profile fields.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `actedUpon` | string (uuid) | Yes | ID of the entity on which the event was performed. |
| `action` | string | Yes | Action taken on the resource, for example `import`. |
| `category` | string | Yes | Resource kind the operation was invoked on, for example `pattern`. |
| `createdAt` | string (date-time) | Yes | Timestamp when the event was recorded. |
| `deletedAt` | string \| null (date-time) | No | Timestamp when the event was soft-deleted; omitted when it was not. |
| `description` | string | Yes | Human-readable summary of what happened. |
| `id` | string (uuid) | Yes | Event ID. |
| `metadata` | object \| null | Yes | Event-specific details; the structure varies by event kind. `null` when the producer attached none. It stays a free-form map; design events fill it with a named shape: RelationshipEvaluationEventMetadata (category `relationship`, action `evaluation`), DesignValidationEventMetadata (category `pattern`, actions `validate`, `deploy`, `undeploy`, `dry-run`) and DesignSavedEventMetadata (category `pattern`, actions `create`, `update`); ScheduleCompletedEventMetadata (category `schedule`, action `completed`); DesignEventIdentity names the design. Never put design contents into event metadata - no `designFile`, `patternFile`, `components`, `relationships`, `trace`, `evaluationResponse`, the raw `summary` or `validationResult`. Meshery Server applies a 16 KB guard that drops oversized metadata down to the identity fields (`designId`, `designName`, `designVersion`, `designLink`, `viewLink`). On an error event, `metadata.error` holds only the MeshKit error, never the design or the request that failed: an EventError (the error's code, rendered descriptions, the causes and remediations that apply, `matchedCauses` and instance `details`; docs/error-definition-contract.md), except that a design validation event whose operation did not complete (`status` `error`) carries it as a DesignEventOperationError. Rows recorded before EventError carry MeshKit's Go field names instead (`Code`, `Severity` as a number, `ShortDescription`, `LongDescription`, `ProbableCause` and `SuggestedRemediation` as lists); readers fall back to those keys when `code` is absent and treat their flat lists as unpaired. Older Meshery Cloud rows may carry the legacy `design_name` and `view_link` keys; readers should fall back to them when `designName` and `viewLink` are absent. `metadata.actors` is an optional list of EventActor entries naming the participants shown for the event; readers that find none fall back to `owner` (person) and `systemId` (system). |
| `operationId` | string (uuid) | Yes | ID correlating the events one operation emitted. |
| `owner` | string (uuid) | No | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `organizationId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `severity` | string | Yes | Event level. MeshKit's producers set one of `emergency`, `alert`, `critical`, `error`, `warning`, `informational`, `debug` or `success`. The set is not closed on the wire - the event write APIs persist the value they are given - so consumers must tolerate other values. |
| `status` | string | Yes | Read state of the event. MeshKit records new events as `unread`, and acknowledged ones become `read`; the event status APIs persist any value they are given, so consumers must tolerate other values. |
| `systemId` | string (uuid) | Yes | ID of the system instance that emitted the event. A Meshery Server sends its server instance ID; an event the provider emits itself carries the nil UUID. A client that registered a connection for its machine (for example a desktop client) sets its connection ID, so an event that records a run names the computer that ran it and can be joined to the claim it released (`Claim.outcomeEventId`) and to the connection (`connections.id`). The value is asserted by the sender and is not checked against the caller's connections. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the event was last updated. |
| `visibility` | string | Yes | Who can see the event. Defaults to `private`. |
| `correlationKey` | string | No | Key of the ongoing condition the event records (see EventPayload.correlationKey and createEvent); omitted for an event that reports no condition. |
| `occurrenceCount` | integer | No | How many occurrences of the condition this event counts. A create without a `correlationKey`, and a call that identifies no user, stores the payload's value exactly as sent, so an omitted count stays omitted. For a call that identifies a user and carries a `correlationKey`, an opening create or a resolving create inserted already resolved stores the payload's `occurrenceCount` (1 when omitted). Later creates that do not resolve add their count. A resolving create on the open event does not add to it. |
| `firstSeenAt` | string (date-time) | No | When the condition's first counted occurrence was seen. A call that identifies no user stores the payload's value exactly as sent. For a call that identifies a user, an opening create stores the payload's `firstSeenAt`, else its `lastSeenAt`, else the time of receipt. An already-resolved insert stores the payload's `firstSeenAt`, else `resolvedAt`. A close keeps the stored time. Omitted when the payload omitted it and the create applied no default. |
| `lastSeenAt` | string (date-time) | No | When the condition was last seen. A call that identifies no user stores the payload's value exactly as sent. For a call that identifies a user, an opening create stores the payload's `lastSeenAt`, else `firstSeenAt`. An already-resolved insert stores the payload's `lastSeenAt`, else `resolvedAt`. Counting an occurrence, or closing one, brings the stored time forward. Omitted when the payload omitted it and the create applied no default. |
| `resolvedAt` | string (date-time) | No | When the condition cleared. A call that identifies no user stores the payload's value exactly as sent and does not close another event. For a call that identifies a user it is omitted while the condition is open, and set by a resolution (see createEvent), which also replaces `severity` and `description` with the payload's when the payload carries them (an omitted field keeps the stored value) and brings `lastSeenAt` forward, after which a new occurrence opens a new event. |
| `source` | string (uri-reference) | No | Which surface emitted the event (CloudEvents-compatible `source`), for example `meshery-server`, `meshery-ui`, `mesheryctl` or `meshery-adapter-istio`; see EventPayload.source. Omitted when the producer did not say. |
| `type` | string | No | CloudEvents-compatible `type`, for example `io.meshery.user.signup`; see EventPayload.type. `category` and `action` stay the event's classification. |
| `specversion` | string | No | The CloudEvents specification version the event is compatible with; see EventPayload.specversion. |
| `traceId` | string | No | W3C Trace Context `trace-id` of the operation the event belongs to, as its client minted it; see EventPayload.traceId. |
| `parentId` | string | No | W3C Trace Context `parent-id` of the sub-operation that emitted the event; see EventPayload.parentId. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/events/delete

Bulk delete events

Servers implementing this contract must change only the events among `ids` the caller may list: its own, every event in the session organization when the caller administers that organization, and every event for a caller holding the all-organizations scope. The response lists only the ids that were changed; an id the caller may not change, like one that does not exist, is left out rather than refused, so the response does not disclose another tenant's event.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/events/delete`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events/delete`

#### Request body

Required, `application/json`.

Payload for bulk-deleting events by ID.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | array of string (uuid) | Yes | UUIDs of the events to delete. |

#### Responses

##### 200 (`application/json`)

Events deleted

Response body returned after bulk event deletion.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `deleted` | array of string (uuid) | No | UUIDs of events that were deleted. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/events/mark-all-read

Mark all events as read

Marks every unread event owned by the authenticated caller as read. System-owned events are not changed. The caller is determined from the authenticated session; clients do not send a user ID.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/events/mark-all-read`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events/mark-all-read`

#### Responses

##### 200 (`application/json`)

All of the caller's unread events were marked as read

Response returned after marking the caller's unread events as read.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | Yes | Human-readable status message. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/events/status

Bulk update event status

Servers implementing this contract must change only the events among `ids` the caller may list: its own, every event in the session organization when the caller administers that organization, and every event for a caller holding the all-organizations scope. The response lists only the ids that were changed; an id the caller may not change, like one that does not exist, is left out rather than refused, so the response does not disclose another tenant's event.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/events/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events/status`

#### Request body

Required, `application/json`.

Payload for bulk-updating the status of events.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | array of string (uuid) | Yes | UUIDs of the events to update. |
| `status` | string | Yes | New status to apply to the selected events. |

#### Responses

##### 200 (`application/json`)

Events updated

Response body returned after bulk event status update.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `updated` | array of string (uuid) | No | UUIDs of events whose status was updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/events/{eventId}

Delete a single event

Servers implementing this contract must change only an event the caller may list: its own, every event in the session organization when the caller administers that organization, and every event for a caller holding the all-organizations scope. An event the caller may not change, like one that does not exist or is already deleted, is 404, so the response does not disclose another tenant's event. An event id alone is never authorization.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/events/{eventId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events/{eventId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `eventId` | path | string (uuid) | Yes | ID of the event. |

#### Responses

##### 204

Event deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/events/{eventId}/status

Update status of a single event

Servers implementing this contract must change only an event the caller may list: its own, every event in the session organization when the caller administers that organization, and every event for a caller holding the all-organizations scope. An event the caller may not change, like one that does not exist or is already deleted, is 404, so the response does not disclose another tenant's event. An event id alone is never authorization.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/events/{eventId}/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/events/{eventId}/status`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `eventId` | path | string (uuid) | Yes | ID of the event. |

#### Request body

Required, `application/json`.

Payload for updating the status of a single event.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | Yes | Current status of the event. |

#### Responses

##### 200 (`application/json`)

Event status updated

Response body returned after updating an event's status.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string (uuid) | No | UUID of the event whose status was updated. |
| `message` | string | No | Human-readable status message. |
| `status` | string | No | Updated status of the event. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 429 (`application/json`)

Too many requests - the caller exceeded the server's per-user request rate for this route family. Wait the number of seconds in `Retry-After` before retrying.

A MeshKit error answered as a JSON body. `error` is the sentence the caller is shown; MeshKit's long description is never serialized. Use the `MeshkitError400`, `MeshkitError401`, `MeshkitError403`, `MeshkitError404`, `MeshkitError409`, `MeshkitError429`, `MeshkitError500` and `MeshkitError502` responses for an operation whose server answers its refusals this way.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | No | MeshKit error code, a component-scoped identifier allocated by the emitting service (e.g. `<component>-<number>`); it is not a stable part of this contract. Omitted for an error that is not a MeshKit error. |
| `error` | string | Yes | The sentence the caller is shown. |
| `planRequirement` | object | No | The call needs a feature or a plan that the acting organization's subscription does not include. Present only on a refusal whose cause is the plan, never on a permission refusal. Nothing was done by the request; the same call succeeds once the organization is on one of `eligiblePlans`. |
| `probableCause` | array of string | No | MeshKit's probable causes of the error. |
| `severity` | string | No | MeshKit severity name. Omitted when MeshKit reports none. |
| `suggestedRemediation` | array of string | No | MeshKit's suggested remediations for the error. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Key

Operations related to users and their authorization keys

### GET /api/identity/orgs/{orgId}/users/keys

Get User Keys

Get all keys based on roles assigned to user

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/users/keys`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/users/keys`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |

#### Responses

##### 200 (`application/json`)

Returns user keys based on roles assigned to user

A paginated list of authorization keys.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Yes | Zero-based page index returned in this response. |
| `pageSize` | integer | Yes | Maximum number of items returned on each page. |
| `totalCount` | integer | Yes | Total number of items across all pages. |
| `keys` | array of object | Yes | Keys returned on the current page. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Meshery

APIs for configuring Meshery Operator, MeshSync, and Meshery Broker.

### GET /api/integrations/connections/{connectionId}/controllers/config

Get controllers configuration for a connection

Returns the controllers configuration for a single Kubernetes connection at every layer: the per-connection override stored on the connection, the current server-wide default, and the resolved effective configuration (override, then server default, then built-in default).

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/controllers/config`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/controllers/config`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |

#### Responses

##### 200 (`application/json`)

Controllers configuration for the connection

Schema: `Meshery Controllers Configuration ConnectionControllersConfig`

##### 400

No description provided.

##### 401

No description provided.

##### 404

No description provided.

##### 500

No description provided.

### PUT /api/integrations/connections/{connectionId}/controllers/config

Update controllers configuration override for a connection

Persists the per-connection controllers configuration override into the connection's metadata and applies the resolved effective configuration to that connection's cluster. Absent fields inherit the server-wide default; an empty document removes the override entirely.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/integrations/connections/{connectionId}/controllers/config`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/integrations/connections/{connectionId}/controllers/config`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |

#### Request body

Optional.

#### Responses

##### 200 (`application/json`)

Updated controllers configuration for the connection

Schema: `Meshery Controllers Configuration ConnectionControllersConfig`

##### 400

No description provided.

##### 401

No description provided.

##### 404

No description provided.

##### 500

No description provided.

### GET /api/system/controllers/config

Get server-wide controllers configuration defaults

Returns the server-wide default configuration for Meshery Operator, MeshSync, and Meshery Broker. These defaults apply to every managed Kubernetes connection that does not override them. Fields that have never been set are absent, meaning the built-in defaults apply.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/config`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/config`

#### Responses

##### 200 (`application/json`)

Server-wide controllers configuration defaults

Schema: `Meshery Controllers Configuration MesheryControllersConfig`

##### 401

No description provided.

##### 500

No description provided.

### PUT /api/system/controllers/config

Update server-wide controllers configuration defaults

Persists the server-wide default configuration for Meshery Operator, MeshSync, and Meshery Broker, then re-applies the effective configuration to every connected Kubernetes connection that inherits the changed fields. Absent fields fall back to built-in defaults.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/config`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/config`

#### Request body

Optional.

#### Responses

##### 200 (`application/json`)

Persisted server-wide controllers configuration defaults

Schema: `Meshery Controllers Configuration MesheryControllersConfig`

##### 400

No description provided.

##### 401

No description provided.

##### 500

No description provided.

## Organization

Operations related to organization management

### GET /api/identity/orgs

Read organizations

Returns organizations for the current user. `all` widens the list to every organization of the deployment and needs View All Organizations; without it the call answers 403. The list does not depend on an acting organization: `X-Current-Orgid` is accepted and does not narrow it. An `X-Current-Orgid` that is not a UUID answers 400.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-based index of the result page to return. |
| `pageSize` | query | integer | No | Maximum number of items returned on each page. |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `all` | query | boolean | No | Get all possible entries |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Organizations response

Paginated list of organizations.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | No | Organizations in this page. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 204

No content

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/identity/orgs

Create an organization

Creates a new organization.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs`

#### Request body

Required, `application/json`.

Body for creating or updating an organization

Payload for creating or updating an organization. Contains only client-settable fields.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | No | Country of the organization. |
| `description` | string | No | Description of the organization. |
| `name` | string | No | Name of the organization. |
| `notifyOrgUpdate` | boolean | No | Indicates whether organization members should be notified of this update. |
| `preferences` | object | No | Organization-level user experience preferences. |
| `region` | string | No | Region of the organization. |

#### Responses

##### 201 (`application/json`)

Single-organization page response

Single-organization wrapper used by current meshery-cloud organization handlers.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | No | Organizations returned in this single-item page wrapper. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/orgs/by-domain

Get organization by domain

Unauthenticated lookup. Servers MUST omit `preferences.schedulePause` and `preferences.riskDefaults` from this response; both are read through getOrgPreferences.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/by-domain`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/by-domain`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `domain` | query | string | Yes | Domain name of the organization to look up. |

#### Responses

##### 200 (`application/json`)

Organization response

An organization in Meshery Cloud. Organizations are the top-level tenancy boundary and own teams, workspaces, environments, designs, and other resources. Learn more at https://docs.meshery.io/concepts/logical/organizations

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | Yes | Country of the organization. |
| `createdAt` | string (date-time) | Yes | Timestamp when the organization was created. |
| `deletedAt` | string (date-time) | No | Timestamp when the organization was soft-deleted. Null while the organization is active. |
| `description` | string | Yes | Description of the organization. |
| `domain` | string \| null | No | Domain of the organization. |
| `id` | string (uuid) | Yes | Organization ID. |
| `metadata` | object | Yes | Free-form metadata associated with the organization, including preferences. |
| `name` | string | Yes | Name of the organization. |
| `owner` | string (uuid) | Yes | Owner user ID of the organization. |
| `region` | string | Yes | Region of the organization. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the organization was last updated. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404

Organization not found

##### 500

Internal server error

### GET /api/identity/orgs/{orgId}

Read an organization

Returns the organization in the single-item page wrapper currently emitted by meshery-cloud.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |

#### Responses

##### 200 (`application/json`)

Single-organization page response

Single-organization wrapper used by current meshery-cloud organization handlers.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | No | Organizations returned in this single-item page wrapper. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/identity/orgs/{orgId}

Update an organization

Updates the organization. Changing `preferences.schedulePause` or `preferences.riskDefaults` is restricted to organization admins (otherwise 403); omitting either keeps its current value unchanged.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |

#### Request body

Required, `application/json`.

Body for creating or updating an organization

Payload for creating or updating an organization. Contains only client-settable fields.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | No | Country of the organization. |
| `description` | string | No | Description of the organization. |
| `name` | string | No | Name of the organization. |
| `notifyOrgUpdate` | boolean | No | Indicates whether organization members should be notified of this update. |
| `preferences` | object | No | Organization-level user experience preferences. |
| `region` | string | No | Region of the organization. |

#### Responses

##### 200 (`application/json`)

Single-organization page response for the updated organization

Single-organization wrapper used by current meshery-cloud organization handlers.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | No | Organizations returned in this single-item page wrapper. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/identity/orgs/{orgId}

Delete an organization

Soft-deletes the organization. An organization that still has live child organizations is not deleted: the request is refused with 409 and nothing changes. Children are neither reparented nor cascade-deleted; delete or leave them first.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |

#### Responses

##### 204

Organization deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409

Conflict - the organization still has live child organizations, so it was not deleted

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/orgs/{orgId}/children

Read the direct child organizations of an organization

Returns the live organizations whose parent is the organization named by orgId, as the ChildOrganization projection. Only direct children are returned; the hierarchy has no depth limit, and a listed child may itself be a parent, but this operation never walks grandchildren or ancestors. Authorization is the View Organizations permission key evaluated in the parent (orgId); a caller without it receives 403 before any lookup, and a parent the caller may see but that has no children is a 200 with an empty page. The Provider Organization is never a parent, so it has no children to list.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/children`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/children`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `page` | query | integer | No | Zero-based index of the result page to return. |
| `pageSize` | query | integer | No | Maximum number of items returned on each page. |

#### Responses

##### 200 (`application/json`)

Direct child organizations of the parent organization

Page of the direct child organizations of one parent. Carries only the organizations list and the total count; it is not the OrganizationsPage wrapper, whose AvailableOrganization rows expose owner and metadata.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | Yes | Direct child organizations in this page. |
| `totalCount` | integer | Yes | Total number of live direct children across all pages. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/identity/orgs/{orgId}/children

Create a child organization

Creates a new organization whose parent is the organization named by orgId. The path is the parent; the body is the same organization payload the flat create accepts (name, country, region, description) and carries no parentId - a parentId in the body is ignored. The parent is stamped at creation and cannot be changed afterwards. Authorization is the Create Organization permission key evaluated in the parent (orgId). The Provider Organization is never a valid parent: naming it, or the "all" scope, as orgId is refused with 403. A missing or soft-deleted parent is 404, and the body does not distinguish the two. An empty name is 400. On success the creator receives Organization Admin in the new child and the response is the same single-organization page wrapper the flat create returns; parentId is absent from it.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/children`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/children`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |

#### Request body

Required, `application/json`.

Body for creating or updating an organization

Payload for creating or updating an organization. Contains only client-settable fields.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | No | Country of the organization. |
| `description` | string | No | Description of the organization. |
| `name` | string | No | Name of the organization. |
| `notifyOrgUpdate` | boolean | No | Indicates whether organization members should be notified of this update. |
| `preferences` | object | No | Organization-level user experience preferences. |
| `region` | string | No | Region of the organization. |

#### Responses

##### 201 (`application/json`)

Single-organization page response for the created child organization

Single-organization wrapper used by current meshery-cloud organization handlers.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `organizations` | array of object | No | Organizations returned in this single-item page wrapper. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/orgs/{orgId}/preferences

Get organization preferences

Returns preferences for the specified organization.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/preferences`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/preferences`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |

#### Responses

##### 200 (`application/json`)

Organization metadata, including preferences

Free-form metadata associated with an organization, including preferences.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `preferences` | object | Yes | Organization-level user experience preferences. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PATCH /api/identity/orgs/{orgId}/preferences

Partially update organization preferences

Merges the body into the organization's stored preferences. Every member of the body is optional: a member that is present replaces that member of the stored preferences as a whole, and a member that is omitted stays unchanged. An empty body changes nothing and returns the current preferences. Members may not be null. Authorization is the same as updating the organization (updateOrg) for every member, and changing `schedulePause` or `riskDefaults` is additionally restricted to organization admins (otherwise 403, and nothing is written). Lifting the pause clears its reason and server-recorded fields exactly as updateOrg does. The optional `If-Match` header makes the write conditional on the entity tag the preferences carried when they were read (see the `ETag` header of getOrgPreferences and of this response): when it no longer matches, the request is refused with 412 and nothing is written. Without `If-Match` the write is unconditional.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/preferences`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/preferences`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `If-Match` | header | string | No | Entity tag of the organization's preferences as last read, from the `ETag` header of getOrgPreferences or patchOrgPreferences. When present the write applies only if it still matches; otherwise 412. |

#### Request body

Required, `application/json`.

Partial update of organization preferences (patchOrgPreferences). Every member is optional: a present member replaces that member of the stored preferences as a whole, and an omitted member stays unchanged. Members are those of PreferencesPayload, with the same schemas, and may not be null.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `authBranding` | object | No | Optional per-organization branding overrides for the auth pages: carousel slides and FAQ entries. Stored as JSON inside organization.metadata.preferences, so no dedicated column backs it. Empty or omitted fields fall back to the platform defaults. |
| `dashboard` | object | No | Preferences specific to dashboard behavior. |
| `links` | object | No | Per-organization overrides for the legal, support, and social links shown on the auth pages and the error page. termsOfService and privacy are the named legal links; support is an open-ended set of named support contacts/links; social carries the organization's brand profiles. Empty or omitted fields fall back to the platform defaults. |
| `riskDefaults` | object | No | The organization's Risk Profile preset per platform, replaced as a whole when present. Changing it requires organization admin; a write from anyone else that changes it is refused with 403. Omitted keeps the current value unchanged. |
| `schedulePause` | object | No | Organization-wide schedule pause. Changing it through updateOrg or patchOrgPreferences requires organization admin; a write from anyone else that changes it is refused with 403. updateOrgSchedulePause sets it under the Pause schedules key instead. Omitted keeps the current pause unchanged; it does not lift the pause. |
| `showAuthCarousel` | boolean | No | Whether the feature carousel renders on the organization's auth pages. Omitted keeps the stored value. |
| `theme` | object | No | UI theme configured for an organization. |

#### Responses

##### 200 (`application/json`)

Organization metadata with the merged preferences

Free-form metadata associated with an organization, including preferences.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `preferences` | object | Yes | Organization-level user experience preferences. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 412

Precondition failed - `If-Match` does not match the current entity tag of the organization's preferences, so nothing was written. Read the preferences again and reapply the change.

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/identity/orgs/{orgId}/teams/{teamId}

Add team to organization or soft delete team

Adds a team to an organization. If request body contains action=delete, tombstones a team by setting its deletedAt timestamp. The team's organization mapping remains intact.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/teams/{teamId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/teams/{teamId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `teamId` | path | string (uuid) | Yes | Team ID. |

#### Request body

Optional, `application/json`.

Optional action payload for POST on /api/identity/orgs/{orgId}/teams/{teamId}.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | No | Internal action to perform on the team resource. |

#### Responses

##### 201 (`application/json`)

Team added to organization or team tombstoned

Schema: `one of object`

One of **object**

Paginated list of team-organization mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `teamsOrganizationsMapping` | array of object | No | Team-organization mapping entries. |
| `totalCount` | integer | No | Total number of items across all pages. |

One of **object**

Paginated list of teams.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `teams` | array of object | No | Teams in this page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400

Bad request

##### 401

Unauthorized

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404

Not found

##### 500

Internal server error

### POST /api/identity/orgs/{orgId}/teams/{teamId}/remove

Remove team from organization

Removes (unassigns) a team from an organization.

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/teams/{teamId}/remove`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/teams/{teamId}/remove`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `teamId` | path | string (uuid) | Yes | Team ID. |

#### Responses

##### 200 (`application/json`)

Team removed from organization

Paginated list of team-organization mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `teamsOrganizationsMapping` | array of object | No | Team-organization mapping entries. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400

Bad request

##### 401

Unauthorized

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404

Not found

##### 500

Internal server error

### POST /api/identity/orgs/{orgId}/users/{userId}

Add user to organization

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/users/{userId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/users/{userId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `userId` | path | string (uuid) | Yes | User ID. |

#### Responses

##### 201 (`application/json`)

User added to organization

Schema: `object`

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401

Unauthorized

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500

Internal server error

### DELETE /api/identity/orgs/{orgId}/users/{userId}

Remove user from organization

- **Authentication:** Bearer JWT
- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/users/{userId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/users/{userId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID. |
| `userId` | path | string (uuid) | Yes | User ID. |

#### Responses

##### 204

User removed from organization

##### 401

Unauthorized

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500

Internal server error

## Performance

APIs for managing Meshery performance profiles.

### GET /api/performance/profiles

List performance profiles

Returns the performance profiles owned by the authenticated user, with pagination, search, and ordering.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Get responses by page |
| `pagesize` | query | string | No | Get responses by pagesize |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |

#### Responses

##### 200 (`application/json`)

Performance profiles

Paginated list of performance profiles.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Yes | Zero-based page index returned in this response. |
| `pageSize` | integer | Yes | Maximum number of items returned on each page. |
| `profiles` | array of object | Yes | Performance profiles in this page. |
| `totalCount` | integer | Yes | Total number of performance profiles across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/performance/profiles

Create or update a performance profile

Creates a new performance profile when the body omits id, or updates the matching existing profile when an id is provided.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles`

#### Request body

Required, `application/json`.

Body for creating or updating a performance profile.

Payload for creating or updating a performance profile. Includes only client-settable fields; server-generated fields (id on create, createdAt, updatedAt, lastRun, totalResults) are populated by the server.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `concurrentRequest` | integer | No | Number of concurrent requests issued by the load generator. |
| `contentType` | string | No | Content-Type header value applied to each load-test request body (e.g. "application/json"). |
| `duration` | string | Yes | Duration of the load test, expressed as a Go duration string (e.g. "30s", "5m", "1h"). |
| `endpoints` | array of string | Yes | Endpoints (URLs) targeted by the performance profile's load test. |
| `id` | string (uuid) | No | Existing performance-profile ID for updates; omit on create. |
| `loadGenerators` | array of string | Yes | Load generators (e.g. fortio, wrk2, nighthawk) to drive the profile's load test. |
| `metadata` | object | No | Free-form metadata associated with the performance profile. |
| `name` | string | Yes | Human-readable name of the performance profile. |
| `owner` | string (uuid) | No | Owner user ID. When omitted, the server infers it from the authenticated user. |
| `qps` | integer | No | Target queries-per-second rate for the load generator. Zero indicates the generator runs unthrottled. |
| `requestBody` | string | No | HTTP request body sent on each load-test request. |
| `requestCookies` | string | No | HTTP request cookies, serialized as JSON, sent on each load-test request. |
| `requestHeaders` | string | No | HTTP request headers, serialized as JSON, sent on each load-test request. |
| `schedule` | string \| null (uuid) | No | Optional schedule ID associating the profile with a recurring run. |
| `serviceMesh` | string | No | Service mesh under test for the profile (e.g. istio, linkerd, consul). Empty string when the profile is mesh-agnostic. |

#### Responses

##### 200 (`application/json`)

Performance profile upserted

A performance profile captures the configuration for a load test run by Meshery against one or more service-mesh endpoints. Profiles are owned by a user and can optionally be associated with a recurring schedule. Learn more at https://docs.meshery.io/tasks/performance-management

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the performance profile. |
| `name` | string | Yes | Human-readable name of the performance profile. |
| `owner` | string (uuid) | Yes | User ID of the profile owner. |
| `schedule` | string \| null (uuid) | No | Optional schedule ID associated with this performance profile. Null when the profile is not bound to a recurring schedule. |
| `loadGenerators` | array of string | No | Load generators (e.g. fortio, wrk2, nighthawk) to drive the profile's load test. |
| `endpoints` | array of string | No | Endpoints (URLs) targeted by the performance profile's load test. |
| `serviceMesh` | string | No | Service mesh under test for the profile (e.g. istio, linkerd, consul). Empty string when the profile is mesh-agnostic. |
| `concurrentRequest` | integer | No | Number of concurrent requests issued by the load generator. |
| `qps` | integer | No | Target queries-per-second rate for the load generator. Zero indicates the generator runs unthrottled. |
| `duration` | string | No | Duration of the load test, expressed as a Go duration string (e.g. "30s", "5m", "1h"). |
| `requestHeaders` | string | No | HTTP request headers, serialized as JSON, sent on each load-test request. Empty string when no headers are configured. |
| `requestCookies` | string | No | HTTP request cookies, serialized as JSON, sent on each load-test request. Empty string when no cookies are configured. |
| `requestBody` | string | No | HTTP request body sent on each load-test request. Empty string when no body is configured. |
| `contentType` | string | No | Content-Type header value applied to each load-test request body (e.g. "application/json"). Empty string when no body is configured. |
| `metadata` | object | No | Free-form metadata associated with the performance profile. |
| `lastRun` | string \| null (date-time) | No | Server-computed timestamp of the most recent load-test run that used this profile. Null until the first run completes. Server-managed; clients must not set this on create/update. |
| `totalResults` | integer | No | Server-computed count of load-test results recorded for this profile. Server-managed; clients must not set this on create/update. |
| `createdAt` | string (date-time) | Yes | Timestamp when the performance profile was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the performance profile was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/performance/profiles/{performanceProfileId}

Get a performance profile by ID

Returns a single performance profile owned by (or visible to) the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles/{performanceProfileId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles/{performanceProfileId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `performanceProfileId` | path | string (uuid) | Yes | Performance profile ID. |

#### Responses

##### 200 (`application/json`)

Performance profile

A performance profile captures the configuration for a load test run by Meshery against one or more service-mesh endpoints. Profiles are owned by a user and can optionally be associated with a recurring schedule. Learn more at https://docs.meshery.io/tasks/performance-management

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the performance profile. |
| `name` | string | Yes | Human-readable name of the performance profile. |
| `owner` | string (uuid) | Yes | User ID of the profile owner. |
| `schedule` | string \| null (uuid) | No | Optional schedule ID associated with this performance profile. Null when the profile is not bound to a recurring schedule. |
| `loadGenerators` | array of string | No | Load generators (e.g. fortio, wrk2, nighthawk) to drive the profile's load test. |
| `endpoints` | array of string | No | Endpoints (URLs) targeted by the performance profile's load test. |
| `serviceMesh` | string | No | Service mesh under test for the profile (e.g. istio, linkerd, consul). Empty string when the profile is mesh-agnostic. |
| `concurrentRequest` | integer | No | Number of concurrent requests issued by the load generator. |
| `qps` | integer | No | Target queries-per-second rate for the load generator. Zero indicates the generator runs unthrottled. |
| `duration` | string | No | Duration of the load test, expressed as a Go duration string (e.g. "30s", "5m", "1h"). |
| `requestHeaders` | string | No | HTTP request headers, serialized as JSON, sent on each load-test request. Empty string when no headers are configured. |
| `requestCookies` | string | No | HTTP request cookies, serialized as JSON, sent on each load-test request. Empty string when no cookies are configured. |
| `requestBody` | string | No | HTTP request body sent on each load-test request. Empty string when no body is configured. |
| `contentType` | string | No | Content-Type header value applied to each load-test request body (e.g. "application/json"). Empty string when no body is configured. |
| `metadata` | object | No | Free-form metadata associated with the performance profile. |
| `lastRun` | string \| null (date-time) | No | Server-computed timestamp of the most recent load-test run that used this profile. Null until the first run completes. Server-managed; clients must not set this on create/update. |
| `totalResults` | integer | No | Server-computed count of load-test results recorded for this profile. Server-managed; clients must not set this on create/update. |
| `createdAt` | string (date-time) | Yes | Timestamp when the performance profile was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the performance profile was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/performance/profiles/{performanceProfileId}

Update a performance profile

Updates the performance profile identified by the path parameter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles/{performanceProfileId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles/{performanceProfileId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `performanceProfileId` | path | string (uuid) | Yes | Performance profile ID. |

#### Request body

Required, `application/json`.

Body for creating or updating a performance profile.

Payload for creating or updating a performance profile. Includes only client-settable fields; server-generated fields (id on create, createdAt, updatedAt, lastRun, totalResults) are populated by the server.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `concurrentRequest` | integer | No | Number of concurrent requests issued by the load generator. |
| `contentType` | string | No | Content-Type header value applied to each load-test request body (e.g. "application/json"). |
| `duration` | string | Yes | Duration of the load test, expressed as a Go duration string (e.g. "30s", "5m", "1h"). |
| `endpoints` | array of string | Yes | Endpoints (URLs) targeted by the performance profile's load test. |
| `id` | string (uuid) | No | Existing performance-profile ID for updates; omit on create. |
| `loadGenerators` | array of string | Yes | Load generators (e.g. fortio, wrk2, nighthawk) to drive the profile's load test. |
| `metadata` | object | No | Free-form metadata associated with the performance profile. |
| `name` | string | Yes | Human-readable name of the performance profile. |
| `owner` | string (uuid) | No | Owner user ID. When omitted, the server infers it from the authenticated user. |
| `qps` | integer | No | Target queries-per-second rate for the load generator. Zero indicates the generator runs unthrottled. |
| `requestBody` | string | No | HTTP request body sent on each load-test request. |
| `requestCookies` | string | No | HTTP request cookies, serialized as JSON, sent on each load-test request. |
| `requestHeaders` | string | No | HTTP request headers, serialized as JSON, sent on each load-test request. |
| `schedule` | string \| null (uuid) | No | Optional schedule ID associating the profile with a recurring run. |
| `serviceMesh` | string | No | Service mesh under test for the profile (e.g. istio, linkerd, consul). Empty string when the profile is mesh-agnostic. |

#### Responses

##### 200 (`application/json`)

Performance profile

A performance profile captures the configuration for a load test run by Meshery against one or more service-mesh endpoints. Profiles are owned by a user and can optionally be associated with a recurring schedule. Learn more at https://docs.meshery.io/tasks/performance-management

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string (uuid) | Yes | Unique identifier for the performance profile. |
| `name` | string | Yes | Human-readable name of the performance profile. |
| `owner` | string (uuid) | Yes | User ID of the profile owner. |
| `schedule` | string \| null (uuid) | No | Optional schedule ID associated with this performance profile. Null when the profile is not bound to a recurring schedule. |
| `loadGenerators` | array of string | No | Load generators (e.g. fortio, wrk2, nighthawk) to drive the profile's load test. |
| `endpoints` | array of string | No | Endpoints (URLs) targeted by the performance profile's load test. |
| `serviceMesh` | string | No | Service mesh under test for the profile (e.g. istio, linkerd, consul). Empty string when the profile is mesh-agnostic. |
| `concurrentRequest` | integer | No | Number of concurrent requests issued by the load generator. |
| `qps` | integer | No | Target queries-per-second rate for the load generator. Zero indicates the generator runs unthrottled. |
| `duration` | string | No | Duration of the load test, expressed as a Go duration string (e.g. "30s", "5m", "1h"). |
| `requestHeaders` | string | No | HTTP request headers, serialized as JSON, sent on each load-test request. Empty string when no headers are configured. |
| `requestCookies` | string | No | HTTP request cookies, serialized as JSON, sent on each load-test request. Empty string when no cookies are configured. |
| `requestBody` | string | No | HTTP request body sent on each load-test request. Empty string when no body is configured. |
| `contentType` | string | No | Content-Type header value applied to each load-test request body (e.g. "application/json"). Empty string when no body is configured. |
| `metadata` | object | No | Free-form metadata associated with the performance profile. |
| `lastRun` | string \| null (date-time) | No | Server-computed timestamp of the most recent load-test run that used this profile. Null until the first run completes. Server-managed; clients must not set this on create/update. |
| `totalResults` | integer | No | Server-computed count of load-test results recorded for this profile. Server-managed; clients must not set this on create/update. |
| `createdAt` | string (date-time) | Yes | Timestamp when the performance profile was created. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the performance profile was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/performance/profiles/{performanceProfileId}

Delete a performance profile

Deletes the performance profile identified by the path parameter and any associated performance results.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles/{performanceProfileId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles/{performanceProfileId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `performanceProfileId` | path | string (uuid) | Yes | Performance profile ID. |

#### Responses

##### 204

Performance profile deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/performance/profiles/{performanceProfileId}/results

List performance results for a profile

Returns paginated load-test results associated with the performance profile identified by the path parameter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/profiles/{performanceProfileId}/results`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/profiles/{performanceProfileId}/results`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `performanceProfileId` | path | string (uuid) | Yes | Performance profile ID. |
| `page` | query | integer | No | Get responses by page |
| `pagesize` | query | string | No | Get responses by pagesize |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |

#### Responses

##### 200 (`application/json`)

Performance results

Paginated list of performance results.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Yes | Zero-based page index returned in this response. |
| `pageSize` | integer | Yes | Maximum number of items returned on each page. |
| `results` | array of object | Yes | Performance results in this page. |
| `totalCount` | integer | Yes | Total number of performance results across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/performance/results

List all performance results

Returns paginated load-test results visible to the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/performance/results`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/performance/results`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Get responses by page |
| `pagesize` | query | string | No | Get responses by pagesize |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `from` | query | string (date) | No | Start date for filtering results by test start time, in YYYY-MM-DD format. |
| `to` | query | string (date) | No | End date for filtering results by test start time, in YYYY-MM-DD format. |

#### Responses

##### 200 (`application/json`)

Performance results

Paginated list of performance results.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Yes | Zero-based page index returned in this response. |
| `pageSize` | integer | Yes | Maximum number of items returned on each page. |
| `results` | array of object | Yes | Performance results in this page. |
| `totalCount` | integer | Yes | Total number of performance results across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Registry

Operations on Meshery's capabilities registry.

### GET /api/registry/categories

List registry categories

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |

#### Responses

##### 200 (`application/json`)

Paginated list of categories.

A page of registry categories.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}

Get registry categories by name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | When `true`, the category name is matched greedily (substring match). |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |

#### Responses

##### 200 (`application/json`)

Paginated list of matching categories.

A page of registry categories.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/components

List components in a category

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/components`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/components`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of components in the category.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/components/{name}

Get components in a category by component name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/components/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/components/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `name` | path | string | Yes | Kind of the component (e.g. `Deployment`). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/models

List registered models in a category

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/models`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/models`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |
| `components` | query | string | No | When `true`, embeds the model's component definitions in the response. |
| `relationships` | query | string | No | When `true`, embeds the model's relationship definitions in the response. |

#### Responses

##### 200 (`application/json`)

Paginated list of models in the category.

A page of registered models.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/models/{model}

Get registered models in a category by model name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/models/{model}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/models/{model}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | When `true`, the model name is matched greedily (substring match). |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |
| `components` | query | string | No | When `true`, embeds the model's component definitions in the response. |
| `relationships` | query | string | No | When `true`, embeds the model's relationship definitions in the response. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching models in the category.

A page of registered models.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/models/{model}/components

List components of a model in a category

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/models/{model}/components`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/models/{model}/components`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/categories/{category}/models/{model}/components/{name}

Get components of a model in a category by component name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/categories/{category}/models/{model}/components/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/categories/{category}/models/{model}/components/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `category` | path | string | Yes | Name of the category. |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `name` | path | string | Yes | Kind of the component (e.g. `Deployment`). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/components

List registered components

Returns a paginated list of components registered in the capabilities registry. Each entry carries a `duplicates` count of other registered entries sharing the same kind, version, and model.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/components`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/components`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of registered components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### POST /api/registry/components

Register a component definition

Registrant-facing channel through which components are registered into the capabilities registry (used by Meshery Adapters and other registrants during capability registration).

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/components`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/components`

#### Request body

Required, `application/json`.

Envelope with which a registrant submits an entity definition for registration into the capabilities registry.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connection` | object | Yes | Connection identifying the registrant. |
| `entity` | string (byte) | Yes | Base64-encoded JSON definition of the entity being registered. |
| `entityType` | string | Yes | Type of the entity being registered (e.g. `component`, `relationship`). |

#### Responses

##### 200

Component registration processed.

##### 400

Bad request.

##### 500

Internal server error.

### GET /api/registry/components/{name}

Get registered components by name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/components/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/components/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `name` | path | string | Yes | Kind of the component (e.g. `Deployment`). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | When `true`, the component name is matched greedily (substring match). |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/export

Export a registered model

Exports a registered model, including its components and relationships, as a downloadable artifact.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/export`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/export`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | query | string | No | ID of the model to export. |
| `name` | query | string | No | Name of the model to export. |
| `version` | query | string | No | Version of the model to export. |
| `outputFormat` | query | string | No | Format of the definitions inside the exported artifact. |
| `fileType` | query | string | No | Type of artifact to produce. |
| `components` | query | boolean | No | Whether to include component definitions in the export. |
| `relationships` | query | boolean | No | Whether to include relationship definitions in the export. |

#### Responses

##### 200 (`application/octet-stream`)

Exported model artifact.

Schema: `string (binary)`

##### 404

The requested resource was not found.

##### 500

Internal server error.

### POST /api/registry/generate

Generate components for packages

Generates component definitions for the named packages (via Artifact Hub), optionally registering the generated components into the registry.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/generate`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/generate`

#### Request body

Required, `application/json`.

Request to generate components for a set of packages.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | array of object | Yes | Packages for which to generate components. |

#### Responses

##### 200 (`application/json`)

Generation results, one item per requested package.

Schema: `array of object`

Array item fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `components` | array of object | No | The generated component definitions. |
| `errors` | array of string | No | Errors encountered while generating components for this package. |
| `name` | string | No | Name of the package the components were generated for. |

##### 400

Bad request.

##### 500

Internal server error.

### GET /api/registry/models

List registered models

Returns a paginated list of models registered in the capabilities registry. Each entry carries a `duplicates` count of other registered entries sharing the same name and version.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `status` | query | string | No | Filter by model status (e.g. `registered`, `ignored`, `duplicate`). |
| `id` | query | string | No | Filter by model ID. |
| `registrant` | query | string | No | Filter by the registrant (host) that registered the model. |
| `version` | query | string | No | Filter by model version. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |
| `components` | query | string | No | When `true`, embeds the model's component definitions in the response. |
| `relationships` | query | string | No | When `true`, embeds the model's relationship definitions in the response. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |

#### Responses

##### 200 (`application/json`)

Paginated list of registered models.

A page of registered models.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}

Get registered models by name

Returns the registered model entries matching the given model name. Multiple entries (versions or duplicate registrations) may match.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | When `true`, the model name is matched greedily (substring match). |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |
| `components` | query | string | No | When `true`, embeds the model's component definitions in the response. |
| `relationships` | query | string | No | When `true`, embeds the model's relationship definitions in the response. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching registered models.

A page of registered models.

Schema: `object`

##### 500

Internal server error.

### DELETE /api/registry/models/{model}

Delete a registered model

Deletes a model from the registry. The path parameter is the model's ID (UUID), not its name.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |

#### Responses

##### 200

Model deleted.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error.

### GET /api/registry/models/{model}/components

List components of a model

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/components`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/components`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of components belonging to the model.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}/components/{name}

Get components of a model by component name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/components/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/components/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `name` | path | string | Yes | Kind of the component (e.g. `Deployment`). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |
| `apiVersion` | query | string | No | Filter components by their API version. |
| `trim` | query | string | No | When `true`, omits large schema payloads from the returned definitions. |
| `annotations` | query | string | No | Annotation filter: `true` returns only annotation entities, `false` excludes them, and `include` returns both. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching components.

A page of registered components.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}/policies

List policies of a model

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/policies`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/policies`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |

#### Responses

##### 200 (`application/json`)

Paginated list of policies belonging to the model.

A page of registered policies.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}/policies/{name}

Get policies of a model by name

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/policies/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/policies/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `name` | path | string | Yes | Name of the policy. |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |

#### Responses

##### 200 (`application/json`)

Paginated list of matching policies.

A page of registered policies.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}/relationships

List relationships of a model

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/relationships`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/relationships`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |

#### Responses

##### 200 (`application/json`)

Paginated list of relationships belonging to the model.

A page of registered relationships.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/models/{model}/relationships/{name}

Get relationships of a model by kind

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/models/{model}/relationships/{name}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/models/{model}/relationships/{name}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `model` | path | string | Yes | Name of the model (for `DELETE /api/registry/models/{model}`, the model's ID). |
| `name` | path | string | Yes | Kind of the relationship (e.g. `hierarchical`, `edge`, `sibling`). |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |

#### Responses

##### 200 (`application/json`)

Paginated list of matching relationships.

A page of registered relationships.

Schema: `object`

##### 500

Internal server error.

### POST /api/registry/register

Import entities into the registry

Imports models and their components and relationships into the capabilities registry from a file, URL, or CSV set, optionally registering them for immediate use.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/register`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/register`

#### Request body

Required, `application/json`.

Schema: `object`

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `importBody` | one of File Import, URL Import, CSV Import, Model Create | Yes | No description provided. |
| `register` | boolean | Yes | The register of the importrequest. |
| `uploadType` | string | Yes | Choose the method you prefer to upload your model file. Select 'File Import' or 'CSV Import' if you have the file on your local system or 'URL Import' if you have the file hosted online. |

#### Responses

##### 200 (`application/json`)

Import processed; response summarizes registered entities and failures.

Summary of an import into the capabilities registry.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `entityCount` | object | No | Counts of imported and failed entities by type. |
| `entityTypeSummary` | object | No | Per-type summaries of imported entities and failures. |
| `errMsg` | string | No | Aggregated, human-readable description of import failures, if any. |
| `modelName` | array of string | No | Names of the models processed by the import. |

##### 400

Bad request.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error.

### GET /api/registry/registrants

List registrants

Returns a paginated list of registrants (hosts) that have registered capabilities into the registry, with a summary count of the entities each has registered.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/registrants`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/registrants`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |

#### Responses

##### 200 (`application/json`)

Paginated list of registrants.

A page of registrants.

Schema: `object`

##### 500

Internal server error.

### GET /api/registry/relationships

List registered relationships

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/relationships`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/relationships`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-indexed page number of the result set. |
| `pageSize` | query | string | No | Number of items per page, or `all` to return every item. |
| `search` | query | string | No | Filter results by a case-insensitive substring match on name. |
| `order` | query | string | No | Field to order the results by. |
| `sort` | query | string | No | Sort direction (`asc` or `desc`). |
| `version` | query | string | No | Filter by model version. |

#### Responses

##### 200 (`application/json`)

Paginated list of registered relationships.

A page of registered relationships.

Schema: `object`

##### 500

Internal server error.

### POST /api/registry/relationships

Register a relationship definition

Registrant-facing channel through which relationships are registered into the capabilities registry.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/relationships`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/relationships`

#### Request body

Required, `application/json`.

Envelope with which a registrant submits an entity definition for registration into the capabilities registry.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connection` | object | Yes | Connection identifying the registrant. |
| `entity` | string (byte) | Yes | Base64-encoded JSON definition of the entity being registered. |
| `entityType` | string | Yes | Type of the entity being registered (e.g. `component`, `relationship`). |

#### Responses

##### 200

Relationship registration processed.

##### 400

Bad request.

##### 500

Internal server error.

### POST /api/registry/validate

Validate values against schemas

Validates a batch of values against their declared schemas (JSON Schema or CUE) and returns a per-item validation verdict.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/validate`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/validate`

#### Request body

Required, `application/json`.

Batch of values to validate against their schemas.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `validationItems` | object | Yes | Items to validate, keyed by a caller-chosen identifier. |
| `validationItems[key].schema` | string | Yes | Schema (JSON Schema or CUE) to validate the value against. |
| `validationItems[key].value` | string | Yes | Value to validate. |
| `validationItems[key].valueType` | string | No | Format of `value`. |

#### Responses

##### 200 (`application/json`)

Validation results keyed by the request item identifiers.

Validation verdicts keyed by the request item identifiers.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `result` | object | Yes | No description provided. |
| `result[key].errors` | array of string | No | Validation errors, empty when the value is valid. |
| `result[key].isValid` | boolean | Yes | Whether the value conforms to its schema. |

##### 400

Bad request.

##### 500

Internal server error.

### POST /api/registry/{entityType}/status

Update the status of a registered entity

Updates the lifecycle status of a registered entity (for example, ignoring or re-enabling a model).

- **Meshery Playground server URL:** `https://playground.meshery.io/api/registry/{entityType}/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/registry/{entityType}/status`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entityType` | path | string | Yes | Type of the registered entity whose status is being updated. |

#### Request body

Required, `application/json`.

Request to update the lifecycle status of a registered entity.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `displayName` | string | No | Display name of the entity, used in the resulting status-change event. |
| `id` | string | No | ID of the registered entity whose status is being updated. |
| `status` | string | Yes | New status of the entity (e.g. `registered`, `ignored`). |

#### Responses

##### 204

Entity status updated.

##### 400

Bad request.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error.

## System

Operational endpoints for Meshery Server.

### GET /api/system/controllers/broker/status

Get the Meshery Broker (NATS) controller status for a connection

Returns the current status of the Meshery Broker (NATS) controller for the given kubernetes connection. Replaces the getNatsStatus GraphQL query.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/broker/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/broker/status`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | query | string (uuid) | Yes | The kubernetes connection ID whose broker status is requested. |

#### Responses

##### 200 (`application/json`)

Broker controller status

Detailed status of a named Meshery controller (MeshSync or Broker) for a kubernetes connection.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `name` | string | Yes | Controller name (e.g. MeshSync, MesheryBroker). |
| `status` | string | Yes | Current controller status. May be composed, e.g. "Connected <endpoint>". |
| `version` | string | Yes | Deployed controller version, when known. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error while resolving controller status.

### GET /api/system/controllers/diagnostics

Get controller diagnostics and remediation for a connection

Returns human-actionable diagnostics for a kubernetes connection's Meshery controllers (operator, MeshSync, broker), derived from their current status and Meshery's live broker connection. Each diagnostic carries a severity, a summary, an explanation, and concrete remediation steps so the UI can render a "Diagnostics" section in the connection detail view. An empty diagnostics list (with healthy=true) means no problems were detected.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/diagnostics`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/diagnostics`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | query | string (uuid) | Yes | The kubernetes connection ID whose diagnostics are requested. |

#### Responses

##### 200 (`application/json`)

Connection controller diagnostics

Diagnostics for a kubernetes connection's Meshery controllers, for rendering a "Diagnostics" section in the connection detail view.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `diagnostics` | array of object | Yes | The diagnostics detected for this connection (possibly empty). |
| `healthy` | boolean | Yes | True when no warning/error diagnostics were detected (informational diagnostics do not affect health). |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error while resolving controller diagnostics.

### GET /api/system/controllers/meshsync/status

Get the MeshSync controller status for a connection

Returns the current status of the MeshSync controller for the given kubernetes connection. Replaces the getMeshsyncStatus GraphQL query.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/meshsync/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/meshsync/status`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | query | string (uuid) | Yes | The kubernetes connection ID whose MeshSync status is requested. |

#### Responses

##### 200 (`application/json`)

MeshSync controller status

Detailed status of a named Meshery controller (MeshSync or Broker) for a kubernetes connection.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `name` | string | Yes | Controller name (e.g. MeshSync, MesheryBroker). |
| `status` | string | Yes | Current controller status. May be composed, e.g. "Connected <endpoint>". |
| `version` | string | Yes | Deployed controller version, when known. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error while resolving controller status.

### GET /api/system/controllers/operator/status

Get the Meshery Operator status for a connection

Returns the current status of the Meshery Operator controller for the given kubernetes connection. Replaces the getOperatorStatus GraphQL query.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/operator/status`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/operator/status`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | query | string (uuid) | Yes | The kubernetes connection ID whose operator status is requested. |

#### Responses

##### 200 (`application/json`)

Operator controller status

Status of a single Meshery controller (operator, MeshSync, or broker) for a kubernetes connection. Element type of the controller-status SSE stream and the operator status response.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `controller` | string | Yes | The controller this status describes. |
| `status` | string | Yes | Current controller status. |
| `version` | string | Yes | Deployed controller version, when known. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error while resolving controller status.

### GET /api/system/controllers/status/subscribe

Stream Meshery controller status over Server-Sent Events

Server-Sent Events (SSE) stream of controller status (operator, MeshSync, broker) for the requested kubernetes connections. Replaces the subscribeMesheryControllersStatus GraphQL subscription. The server emits the full status array as an unnamed SSE event (`data: <json>` followed by a blank line) on subscribe and again whenever any controller's status changes; a comment keepalive is sent periodically. Consume with a native EventSource, not a buffered JSON client.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/controllers/status/subscribe`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/controllers/status/subscribe`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionIds` | query | array of string (uuid) | No | Kubernetes connection IDs to watch. Repeatable (connectionIds=<id>&connectionIds=<id>). |

#### Responses

##### 200 (`text/event-stream`)

An open text/event-stream of controller status snapshots.

SSE frames. Each `data:` line is a JSON array of ControllerStatus items.

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

### GET /api/system/database

Get a summary of the Meshery server's database

Returns a paginated summary of Meshery database tables and row counts.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/database`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/database`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Zero-based page index for the table list. |
| `pageSize` | query | integer | No | Number of tables to include per page. |
| `search` | query | string | No | Substring filter applied to table names. |
| `sort` | query | string | No | Column to order the table list by. |
| `order` | query | string | No | Sort direction for the `sort` column. |

#### Responses

##### 200 (`application/json`)

Database summary

Paginated summary of the Meshery server's embedded database.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | Yes | Zero-based page index of the returned table slice. |
| `pageSize` | integer | Yes | Number of tables included in this page. |
| `recordCount` | integer | Yes | Aggregate row count across the tables returned in this page. |
| `tables` | array of object | Yes | Tables included in this page, with per-table row counts. |
| `totalTables` | integer | Yes | Total number of tables in the database matching the search filter. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error

### DELETE /api/system/database/reset

Reset the Meshery server's database

Resets the Meshery server database. This is a destructive operation.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/database/reset`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/database/reset`

#### Responses

##### 200 (`application/json`)

Database reset

Status message response.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | Yes | Human-readable status message. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Internal server error during reset (archive, drop, migrate, or reseed).

### POST /api/system/kubernetes

Import a kubeconfig

Uploads a kubeconfig and registers each discovered context as a Kubernetes connection. Unreachable contexts are still registered as discovered connections; reachability only gates the transition to connected. The optional `contexts` and `selectedContexts` form fields scope and configure the import.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/kubernetes`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/kubernetes`

#### Request body

Required, `multipart/form-data`.

Multipart form payload for importing a kubeconfig. `contexts` and `selectedContexts` are JSON-encoded strings because they travel as multipart form fields alongside the file.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `contexts` | string | No | JSON-encoded object mapping a discovered context ID to per-context import options, e.g. `{"<contextId>": {"meshsyncDeploymentMode": "operator", "name": "my-cluster"}}`. `meshsyncDeploymentMode` selects how MeshSync runs for the resulting connection; `name` overrides the connection name. |
| `k8sfile` | string (binary) | Yes | Kubeconfig file contents. |
| `selectedContexts` | string | No | JSON-encoded array of discovered context IDs to import. When absent, every context discovered in the kubeconfig is imported. |

#### Responses

##### 200 (`application/json`)

Discovered contexts bucketed by import outcome.

Discovered kubeconfig contexts bucketed by import outcome. Every bucket is always present (empty when no context landed in it).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `connectedContexts` | array of object | Yes | Contexts whose connection already exists in (or transitioned to) the connected state. |
| `erroredContexts` | array of object | Yes | Contexts that could not be saved as connections. The failure detail is recorded in the emitted event's metadata, not on the context object. |
| `ignoredContexts` | array of object | Yes | Contexts whose connection is in the ignored state. |
| `registeredContexts` | array of object | Yes | Contexts newly registered as discovered connections. |

##### 400

Missing or unparsable kubeconfig, or malformed `contexts` / `selectedContexts` JSON.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Failed to retrieve the user token from the request context.

### POST /api/system/kubernetes/contexts

Discover kubeconfig contexts

Parses an uploaded kubeconfig and returns its contexts - including unreachable ones, flagged via `reachable` - without persisting any connection. Lets a client present the discovered contexts for selection before importing them.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/kubernetes/contexts`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/kubernetes/contexts`

#### Request body

Required, `multipart/form-data`.

Multipart form payload for kubeconfig context discovery.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `k8sfile` | string (binary) | Yes | Kubeconfig file contents. |

#### Responses

##### 200 (`application/json`)

Contexts discovered in the uploaded kubeconfig.

Schema: `array of object`

Array item fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `auth` | object | No | Authentication material for the context (token or kubeconfig reference), sourced from the connection's credential secret. |
| `cluster` | object | No | Cluster definition for the context (certificate authority and server details), sourced from the connection's credential secret. |
| `connectionId` | string (uuid) | No | ID of the connection this context was projected from. |
| `createdAt` | string (date-time) | No | Timestamp when the underlying connection was created. |
| `createdBy` | string (uuid) | No | ID of the user who registered the context. |
| `deploymentType` | string | No | How Meshery is deployed relative to the cluster (e.g. in_cluster, out_of_cluster). |
| `id` | string | No | Stable identifier of the Kubernetes context, assigned when the context is registered. Not a UUID; carried in connection metadata. |
| `kubernetesServerId` | string (uuid) | No | ID of the Kubernetes server associated with the context. |
| `mesheryInstanceId` | string (uuid) | No | ID of the Meshery instance the context is registered with. |
| `name` | string | No | Human-readable name of the Kubernetes context. |
| `owner` | string (uuid) | No | ID of the user who owns the underlying connection. |
| `reachable` | boolean | No | Whether this context's API server answered the probe run while its kubeconfig was processed. Discovery and import surface unreachable contexts too, so they can still be registered; reachability only gates the connected transition. |
| `server` | string | No | API server URL of the Kubernetes cluster. |
| `updatedAt` | string (date-time) | No | Timestamp when the underlying connection was last updated. |
| `version` | string | No | Kubernetes server version of the cluster. |

##### 400

Missing or unparsable kubeconfig.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Failed to retrieve the provider token for the request.

### GET /api/system/kubernetes/ping

Ping a Kubernetes connection

Verifies connectivity to the Kubernetes cluster behind a connection by fetching the API server version.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/kubernetes/ping`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/kubernetes/ping`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `connectionId` | query | string (uuid) | Yes | ID of the Kubernetes connection whose cluster to ping. |

#### Responses

##### 200 (`application/json`)

Cluster is reachable.

Result of pinging a Kubernetes connection's API server.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `server_version` | string | Yes | Version string reported by the cluster's API server. The wire field is `server_version` - this endpoint's published wire casing predates the camelCase convention and is preserved within this API version. |

##### 400

Missing `connectionId` query parameter, or the stored kubeconfig is invalid.

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404

No Kubernetes context found for the given connection ID.

##### 500

Failed to reach the cluster or fetch its server version.

### GET /api/system/sync

Get initial session bootstrap data

Returns session bootstrap data for the authenticated user.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/sync`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/sync`

#### Responses

##### 200 (`application/json`)

Session sync payload

Session bootstrap payload for the authenticated user.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `k8sConfig` | array of object | No | Kubernetes contexts currently tracked by the Meshery server. |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500

Marshal error while serializing the session sync payload.

### GET /api/system/version

Get the running Meshery server's version metadata

Returns version metadata for the running Meshery service.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/system/version`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/system/version`

#### Responses

##### 200 (`application/json`)

Server version metadata

Version metadata for a running Meshery service.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `build` | string | No | Build identifier (typically the git tag of the running binary). |
| `commitsha` | string | No | Git commit SHA of the running service. The wire field is `commitsha`. |
| `latest` | string | No | Latest available Meshery release tag fetched from GitHub. |
| `outdated` | boolean | No | True when the running build is older than the latest available release. |
| `releaseChannel` | string | No | Release channel of the running binary (e.g. `stable`, `edge`). |
| `version` | string | No | Meshery Cloud deployment version. |

##### 500

Encoding error while serializing the version payload.

## User

Operations related to users

### GET /api/identity/orgs/{orgId}/users

Get organization users

Returns organization users, optionally filtered by team membership.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/orgs/{orgId}/users`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/orgs/{orgId}/users`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | path | string (uuid) | Yes | Organization ID |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Get responses by page size |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `filter` | query | string | No | Get filtered reponses |
| `teamId` | query | string (uuid) | No | Optional team filter when listing organization users |

#### Responses

##### 200 (`application/json`)

Paginated list of organization users

Paginated list of users with organization and team role context

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | array of object | No | The data of the userspageforadmin. |
| `page` | integer | No | Current page number of the result set. |
| `pageSize` | integer | No | Number of items per page. |
| `totalCount` | integer | No | Total number of items available. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/users/profile

Get current user profile

Returns the profile of the signed-in user. An `X-Current-Orgid` that is not a UUID answers 400.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/users/profile`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/users/profile`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Current user profile and role context

Represents a user

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `acceptedTermsAt` | string (date-time) | No | Timestamp when user accepted terms and conditions |
| `avatarUrl` | string (uri) | No | URL to user's avatar image |
| `bio` | string | No | User's biography or description |
| `country` | object | No | User's country information stored as JSONB |
| `createdAt` | string (date-time) | Yes | Timestamp when the user record was created |
| `deletedAt` | string \| null (date-time) | Yes | Timestamp when the user record was soft-deleted (null if not deleted) |
| `email` | string (email) | Yes | User's email address |
| `firstLoginTime` | string (date-time) | No | Timestamp of user's first login |
| `firstName` | string | Yes | User's first name |
| `id` | string (uuid) | Yes | Unique identifier for the user |
| `lastLoginTime` | string (date-time) | Yes | Timestamp of user's most recent login |
| `lastName` | string | No | User's last name. Absent for a member whose identity provider supplies none (for example an SSO member). |
| `organizations` | object | No | Organizations the user belongs to with role information |
| `preferences` | object | No | User preferences stored as JSONB |
| `provider` | string | Yes | Authentication provider (e.g., Google, Github) |
| `region` | object | No | User's region information stored as JSONB |
| `roleNames` | array of string | No | Names of the global roles assigned to the user. Free-form, user-generated values sourced from the roles table (role_name is a varchar, not a fixed enumeration); the seeded system roles such as "admin", "organization admin" and "user" are a subset, not the whole set. |
| `socials` | array of object | No | Various online profiles associated with the user account |
| `status` | string | Yes | User account status |
| `teams` | object | No | Teams the user belongs to with role information |
| `updatedAt` | string (date-time) | Yes | Timestamp when the user record was last updated |
| `userId` | string | Yes | Legacy IdP-derived identifier. Removed in v1beta3; resolve users by id or email. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/users/profile/{id}

Get user profile by ID

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/users/profile/{id}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/users/profile/{id}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | string (uuid) | Yes | User ID |

#### Responses

##### 200 (`application/json`)

User profile for the requested ID

Represents a user

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `acceptedTermsAt` | string (date-time) | No | Timestamp when user accepted terms and conditions |
| `avatarUrl` | string (uri) | No | URL to user's avatar image |
| `bio` | string | No | User's biography or description |
| `country` | object | No | User's country information stored as JSONB |
| `createdAt` | string (date-time) | Yes | Timestamp when the user record was created |
| `deletedAt` | string \| null (date-time) | Yes | Timestamp when the user record was soft-deleted (null if not deleted) |
| `email` | string (email) | Yes | User's email address |
| `firstLoginTime` | string (date-time) | No | Timestamp of user's first login |
| `firstName` | string | Yes | User's first name |
| `id` | string (uuid) | Yes | Unique identifier for the user |
| `lastLoginTime` | string (date-time) | Yes | Timestamp of user's most recent login |
| `lastName` | string | No | User's last name. Absent for a member whose identity provider supplies none (for example an SSO member). |
| `organizations` | object | No | Organizations the user belongs to with role information |
| `preferences` | object | No | User preferences stored as JSONB |
| `provider` | string | Yes | Authentication provider (e.g., Google, Github) |
| `region` | object | No | User's region information stored as JSONB |
| `roleNames` | array of string | No | Names of the global roles assigned to the user. Free-form, user-generated values sourced from the roles table (role_name is a varchar, not a fixed enumeration); the seeded system roles such as "admin", "organization admin" and "user" are a subset, not the whole set. |
| `socials` | array of object | No | Various online profiles associated with the user account |
| `status` | string | Yes | User account status |
| `teams` | object | No | Teams the user belongs to with role information |
| `updatedAt` | string (date-time) | Yes | Timestamp when the user record was last updated |
| `userId` | string | Yes | Legacy IdP-derived identifier. Removed in v1beta3; resolve users by id or email. |

##### 301

Merged-away user ID; redirects to the surviving canonical account's equivalent profile path

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/users/search

Search users

Searches user accounts by name, username, or email and returns the SearchableUser collaboration projection. Serves authenticated people-picker flows such as sharing a design with other users. A blank search returns an empty page.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/users/search`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/users/search`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `filter` | query | string | No | Get filtered reponses |

#### Responses

##### 200 (`application/json`)

Paginated list of matching users in the searchable projection

Paginated list of users in the searchable collaboration projection

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | array of object | Yes | Matching user records for the requested page. |
| `page` | integer | Yes | Current page number of the result set. |
| `pageSize` | integer | Yes | Number of items per page. |
| `totalCount` | integer | Yes | Total number of items available. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/identity/users/{userId}/emails

Get email addresses for a user

Returns all email addresses associated with a user account: the single live primary address (mirrored in users.email) and any secondary addresses accumulated from account consolidation or explicit addition.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/identity/users/{userId}/emails`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/identity/users/{userId}/emails`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `userId` | path | string (uuid) | Yes | ID of the user |

#### Responses

##### 200 (`application/json`)

Email addresses associated with the requested user

Schema: `array of object`

Array item fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | string (date-time) | Yes | No description provided. |
| `deletedAt` | string \| null (date-time) | No | SQL null Timestamp to handle null values of time. |
| `email` | string (email) | Yes | The email address |
| `id` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `isPrimary` | boolean | Yes | Exactly one live primary address per user; mirrors users.email |
| `source` | string | Yes | How this address became associated with the account |
| `updatedAt` | string (date-time) | Yes | No description provided. |
| `userId` | string (uuid) | Yes | A Universally Unique Identifier used to uniquely identify entities in Meshery. The UUID core definition is used across different schemas. |
| `verified` | boolean | Yes | Whether the address was verified (per Kratos verifiable addresses) at record time |

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/users

Get public users

Returns the publicly viewable user directory. Records are reduced to the PublicUser projection (username and avatar); personally identifying fields such as email and real names are never served on this unauthenticated path.

- **Authentication:** No authentication required
- **Meshery Playground server URL:** `https://playground.meshery.io/api/users`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/users`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `filter` | query | string | No | Get filtered reponses |

#### Responses

##### 200 (`application/json`)

Paginated list of public users

Paginated list of publicly viewable user records

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | array of object | Yes | Public user records for the requested page. |
| `page` | integer | Yes | Current page number of the result set. |
| `pageSize` | integer | Yes | Number of items per page. |
| `totalCount` | integer | Yes | Total number of items available. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

## Workspace

### GET /api/workspaces

Get all workspaces

Gets all workspaces accessible to the current user, optionally scoped to a specific organization. Without orgId the listing spans every organization the caller is a member of, so a caller with one organization (an anonymous user, for example) gets that organization's workspaces. An orgId that is not a UUID is answered 400. When `X-Current-Orgid` is also sent, it must name the same organization as the `orgId` query; a mismatch is refused with a 400 (the organization selector in docs/mcp-operation-contract.md).

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orgId` | query | string (uuid) | No | Organization ID used to scope the workspace listing. |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used for assignment and soft-delete filters. |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Workspaces

Paginated list of workspaces.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |
| `workspaces` | array of object | No | List of workspaces with resolved owner details. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/workspaces

Create a workspace

Creates a new workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces`

#### Request body

Required, `application/json`.

Body for creating a workspace

Payload for creating a workspace.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | No | Description of the workspace. |
| `metadata` | object | No | Metadata associated with the workspace. |
| `name` | string | Yes | Name of the workspace. |
| `organizationId` | string (uuid) | Yes | Organization ID. |

#### Responses

##### 201 (`application/json`)

Created workspace

A workspace is a logical grouping of resources within an organization. Workspaces provide a way to organize environments, designs, teams, and views. Learn more at https://docs.meshery.io/concepts/logical/workspaces

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | string (date-time) | Yes | Timestamp when the workspace was created. |
| `deletedAt` | string (date-time) | No | Timestamp when the workspace was soft-deleted. Null while the workspace is active. |
| `description` | string | No | Description of the workspace. |
| `id` | string (uuid) | Yes | No description provided. |
| `metadata` | object | No | Metadata associated with the workspace. |
| `name` | string | Yes | Name of the workspace. |
| `organizationId` | string (uuid) | Yes | Organization to which this workspace belongs. |
| `owner` | string (uuid) | No | User ID of the workspace owner. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the workspace was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/workspaces/{workspaceId}

Get a workspace by ID

Gets a workspace by its ID. With `X-Current-Orgid`, a workspace outside the named organization answers the same 404 as an unknown one.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `X-Current-Orgid` | header | string | No | Organization the call acts in, by ID (a UUID). When present, the server resolves the session organization from it instead of the caller's selected organization, and runs its membership and permission checks there. A caller who is not a live member of the named organization receives the same 404 as an unknown resource. Omitted, a path or query `orgId` the operation takes names the organization when sent; otherwise the caller's selected organization applies when it is not nil; otherwise the server defaults among the caller's live organizations, using the only one when exactly one qualifies. When the call needs an acting organization and several qualify, an operation that declares the OrganizationSelectionRequired response answers 409 `organization_selection_required`. The resolution order is in docs/mcp-operation-contract.md, the organization selector. |

#### Responses

##### 200 (`application/json`)

Workspace

A workspace is a logical grouping of resources within an organization. Workspaces provide a way to organize environments, designs, teams, and views. Learn more at https://docs.meshery.io/concepts/logical/workspaces

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | string (date-time) | Yes | Timestamp when the workspace was created. |
| `deletedAt` | string (date-time) | No | Timestamp when the workspace was soft-deleted. Null while the workspace is active. |
| `description` | string | No | Description of the workspace. |
| `id` | string (uuid) | Yes | No description provided. |
| `metadata` | object | No | Metadata associated with the workspace. |
| `name` | string | Yes | Name of the workspace. |
| `organizationId` | string (uuid) | Yes | Organization to which this workspace belongs. |
| `owner` | string (uuid) | No | User ID of the workspace owner. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the workspace was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 403 (`text/plain`)

Forbidden

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 409 (`application/json`)

Conflict - the call needs an organization, none was named, and more than one of the caller's organizations qualifies. Pass one of `choices[].id` as `X-Current-Orgid` (the `organizationId` tool argument). The body's `code` is `organization_selection_required`.

The call needs an acting organization, the caller named none, and more than one of the caller's live organizations qualifies. Nothing was done by this request. Repeat it naming one of `choices` as `X-Current-Orgid` (the `organizationId` tool argument).

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `choices` | array of object | Yes | The caller's own live organizations the call could act in. Pass one `id` as `X-Current-Orgid`. |
| `code` | string | Yes | Machine-readable reason. Always `organization_selection_required` for this body. |
| `message` | string | Yes | The sentence the caller is shown. |

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### PUT /api/workspaces/{workspaceId}

Update a workspace

Updates a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |

#### Request body

Required, `application/json`.

Body for updating a workspace

Payload for updating a workspace.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | No | Description of the workspace. |
| `metadata` | object | No | Metadata associated with the workspace. |
| `name` | string | No | Name of the workspace. |
| `organizationId` | string (uuid) | Yes | Organization ID. |

#### Responses

##### 200 (`application/json`)

Workspace

A workspace is a logical grouping of resources within an organization. Workspaces provide a way to organize environments, designs, teams, and views. Learn more at https://docs.meshery.io/concepts/logical/workspaces

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | string (date-time) | Yes | Timestamp when the workspace was created. |
| `deletedAt` | string (date-time) | No | Timestamp when the workspace was soft-deleted. Null while the workspace is active. |
| `description` | string | No | Description of the workspace. |
| `id` | string (uuid) | Yes | No description provided. |
| `metadata` | object | No | Metadata associated with the workspace. |
| `name` | string | Yes | Name of the workspace. |
| `organizationId` | string (uuid) | Yes | Organization to which this workspace belongs. |
| `owner` | string (uuid) | No | User ID of the workspace owner. |
| `updatedAt` | string (date-time) | Yes | Timestamp when the workspace was last updated. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/workspaces/{workspaceId}

Delete a workspace

Deletes a workspace by its ID.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |

#### Responses

##### 204

Workspace deleted

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/workspaces/{workspaceId}/designs

Get designs assigned to a workspace

Gets designs assigned to or available for a workspace depending on the filter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/designs`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/designs`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used for assignment and soft-delete filters. |

#### Responses

##### 200 (`application/json`)

Designs

Paginated list of designs.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `designs` | array of object | No | Designs in this page. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/workspaces/{workspaceId}/designs/{designId}

Assign a design to a workspace

Assigns a design to a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/designs/{designId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/designs/{designId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `designId` | path | string (uuid) | Yes | Design ID |

#### Responses

##### 200 (`application/json`)

Workspace design mappings

Paginated list of workspace-design mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |
| `workspacesDesignsMapping` | array of object | No | Workspace-design mapping entries. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/workspaces/{workspaceId}/designs/{designId}

Unassign a design from a workspace

Removes a design from a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/designs/{designId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/designs/{designId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `designId` | path | string (uuid) | Yes | Design ID |

#### Responses

##### 204

Workspace design mapping removed

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/workspaces/{workspaceId}/environments

Get environments assigned to a workspace

Gets environments assigned to or available for a workspace depending on the filter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/environments`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/environments`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used for assignment and soft-delete filters. |

#### Responses

##### 200 (`application/json`)

Environments

Paginated list of environments.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `environments` | array of object | No | Environments associated with this resource. |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/workspaces/{workspaceId}/environments/{environmentId}

Assign an environment to a workspace

Assigns an environment to a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/environments/{environmentId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/environments/{environmentId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `environmentId` | path | string (uuid) | Yes | Environment ID |

#### Responses

##### 200 (`application/json`)

Workspace environment mappings

Paginated list of workspace-environment mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |
| `workspacesEnvironmentsMapping` | array of object | No | Workspace-environment mapping entries. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/workspaces/{workspaceId}/environments/{environmentId}

Unassign an environment from a workspace

Removes an environment from a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/environments/{environmentId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/environments/{environmentId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `environmentId` | path | string (uuid) | Yes | Environment ID |

#### Responses

##### 204

Workspace environment mapping removed

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/workspaces/{workspaceId}/teams

Get teams assigned to a workspace

Gets teams assigned to or available for a workspace depending on the filter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/teams`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/teams`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used for assignment and soft-delete filters. |

#### Responses

##### 200 (`application/json`)

Teams

Paginated list of teams

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Current page number of the result set. |
| `pageSize` | integer | No | Number of items per page. |
| `teams` | array of object | No | The teams of the teampage. |
| `totalCount` | integer | No | Total number of items available. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/workspaces/{workspaceId}/teams/{teamId}

Assign a team to a workspace

Assigns a team to a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/teams/{teamId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/teams/{teamId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `teamId` | path | string (uuid) | Yes | Team ID |

#### Responses

##### 200 (`application/json`)

Workspace team mappings

Paginated list of workspace-team mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |
| `workspacesTeamsMapping` | array of object | No | Workspace-team mapping entries. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/workspaces/{workspaceId}/teams/{teamId}

Unassign a team from a workspace

Removes a team from a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/teams/{teamId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/teams/{teamId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `teamId` | path | string (uuid) | Yes | Team ID |

#### Responses

##### 204

Workspace team mapping removed

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### GET /api/workspaces/{workspaceId}/views

Get views assigned to a workspace

Gets views assigned to or available for a workspace depending on the filter.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/views`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/views`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `search` | query | string | No | Get responses that match search param value |
| `order` | query | string | No | Get ordered responses |
| `page` | query | integer | No | Get responses by page |
| `pageSize` | query | integer | No | Number of responses to return per page. Canonical camelCase pagination parameter; prefer this over the deprecated all-lowercase `pagesize`. |
| `pagesize` | query | integer | No | Get responses by pagesize. Deprecated alias of pageSize. |
| `filter` | query | string | No | JSON-encoded filter string used for assignment and soft-delete filters. |

#### Responses

##### 200 (`application/json`)

Views

Paginated list of views with location enrichment.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | No description provided. |
| `page_size` | integer | No | No description provided. |
| `total_count` | integer | No | No description provided. |
| `views` | array of object | No | Views in this page, enriched with workspace and organization context. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### POST /api/workspaces/{workspaceId}/views/{viewId}

Assign a view to a workspace

Assigns a view to a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/views/{viewId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/views/{viewId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `viewId` | path | string (uuid) | Yes | View ID |

#### Responses

##### 200 (`application/json`)

Workspace view mappings

Paginated list of workspace-view mappings.

Schema fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | integer | No | Zero-based page index returned in this response. |
| `pageSize` | integer | No | Maximum number of items returned on each page. |
| `totalCount` | integer | No | Total number of items across all pages. |
| `workspacesViewsMapping` | array of object | No | Workspace-view mapping entries. |

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`

### DELETE /api/workspaces/{workspaceId}/views/{viewId}

Unassign a view from a workspace

Removes a view from a workspace.

- **Meshery Playground server URL:** `https://playground.meshery.io/api/workspaces/{workspaceId}/views/{viewId}`
- **Meshery Server URL (controlled via PORT environment variable):** `http://localhost:9081/api/workspaces/{workspaceId}/views/{viewId}`

#### Parameters

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `workspaceId` | path | string (uuid) | Yes | Workspace ID |
| `viewId` | path | string (uuid) | Yes | View ID |

#### Responses

##### 204

Workspace view mapping removed

##### 400 (`text/plain`)

Invalid request body or request param

Schema: `string`

##### 401 (`text/plain`)

Expired JWT token used or insufficient privilege

Schema: `string`

##### 404 (`text/plain`)

Result not found

Schema: `string`

##### 500 (`text/plain`)

Internal server error

Schema: `string`
