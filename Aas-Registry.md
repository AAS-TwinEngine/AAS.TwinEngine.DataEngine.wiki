### Purpose

The **AAS Registry** API exposes **Shell Descriptors**. It allows clients to:
- Discover which **Asset Administration Shells** exist.
- Retrieve descriptors for specific shells.

### Main Endpoints

#### Get ShellDescriptors

- **Method:** `GET`
- **Route:** `/shell-descriptors`
- **Query parameters:**
  - `limit` *(int, optional)* – Maximum number of items to return.
  - `cursor` *(string, optional)* – Paging cursor for fetching the next page.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of **ShellDescriptor** objects.
  - `404 Not Found` – No shell descriptors could be found.
  - `500 Internal Server Error` – Unexpected server error.

```json
{
  "paging_metadata": {
    "cursor": null
  },
  "result": [
    {
      "description": null,
      "displayName": null,
      "extensions": null,
      "administration": null,
      "assetKind": "Instance",
      "assetType": null,
      "endpoints": [
        {
          "interface": "AAS-3.1",
          "protocolInformation": {
            "href": "http://localhost:8080/shells/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vaWRzL2Fhcy8wMDAtMDAx",
            "endpointProtocol": "http",
            "endpointProtocolVersion": null,
            "subprotocol": null,
            "subprotocolBody": null,
            "subprotocolBodyEncoding": null,
            "securityAttributes": null
          }
        }
      ],
      "globalAssetId": "https://mm-software.com/ids/assets/000-001",
      "idShort": "Product1",
      "id": "https://mm-software.com/ids/aas/000-001",
      "specificAssetIds": [
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "SerialNumber",
          "value": "SN-FMABC1234-9804820",
          "externalSubjectId": null
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "BatchId",
          "value": "BATCH-2022-001",
          "externalSubjectId": null
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "LotNumber",
          "value": "LOT-DE-77881",
          "externalSubjectId": null
        }
      ],
      "submodelDescriptors": null
    },
    {
      "description": null,
      "displayName": null,
      "extensions": null,
      "administration": null,
      "assetKind": "Instance",
      "assetType": null,
      "endpoints": [
        {
          "interface": "AAS-3.1",
          "protocolInformation": {
            "href": "http://localhost:8080/shells/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vaWRzL2Fhcy8wMDAtMDAy",
            "endpointProtocol": "http",
            "endpointProtocolVersion": null,
            "subprotocol": null,
            "subprotocolBody": null,
            "subprotocolBodyEncoding": null,
            "securityAttributes": null
          }
        }
      ],
      "globalAssetId": "https://mm-software.com/ids/assets/000-002",
      "idShort": "Product2",
      "id": "https://mm-software.com/ids/aas/000-002",
      "specificAssetIds": [
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "SerialNumber",
          "value": "SN-FMABC1238-9804821",
          "externalSubjectId": null
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "BatchId",
          "value": "BATCH-2022-001",
          "externalSubjectId": null
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "LotNumber",
          "value": "LOT-IN-77882",
          "externalSubjectId": null
        }
      ],
      "submodelDescriptors": null
    }
  ]
}
```
  
#### Get ShellDescriptor by ID

- **Method:** `GET`
- **Route:** `/shell-descriptors/{aasIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell. (Base64URL encoded)
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a single **ShellDescriptor**.
  - `400 Bad Request` – The provided `aasIdentifier` is invalid.
  - `404 Not Found` – No shell descriptor found for the given identifier.
  - `500 Internal Server Error` – Unexpected server error.

```json
 {
  "description": null,
  "displayName": null,
  "extensions": null,
  "administration": null,
  "assetKind": "Instance",
  "assetType": null,
  "endpoints": [
    {
      "interface": "AAS-3.1",
      "protocolInformation": {
        "href": "http://localhost:8080/shells/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vaWRzL2Fhcy8wMDAtMDAx",
        "endpointProtocol": "http",
        "endpointProtocolVersion": null,
        "subprotocol": null,
        "subprotocolBody": null,
        "subprotocolBodyEncoding": null,
        "securityAttributes": null
      }
    }
  ],
  "globalAssetId": "https://mm-software.com/ids/assets/000-001",
  "idShort": "Product1",
  "id": "https://mm-software.com/ids/aas/000-001",
  "specificAssetIds": [
    {
      "semanticId": null,
      "supplementalSemanticIds": null,
      "name": "SerialNumber",
      "value": "SN-FMABC1234-9804820",
      "externalSubjectId": null
    },
    {
      "semanticId": null,
      "supplementalSemanticIds": null,
      "name": "BatchId",
      "value": "BATCH-2022-001",
      "externalSubjectId": null
    },
    {
      "semanticId": null,
      "supplementalSemanticIds": null,
      "name": "LotNumber",
      "value": "LOT-DE-77881",
      "externalSubjectId": null
    }
  ],
  "submodelDescriptors": null
}
```

### Shell Descriptor Composition Requirements

For shell descriptor composition, DataEngine requires:
- Metadata (`id`, `idShort`, `globalAssetId`, `specificAssetIds`) from the Plugin (`GET /metadata/shells` or `GET /metadata/shells/{encodedId}`).
- A resolvable `shellTemplateId` based on configured `ShellTemplateMappings` and `AasIdExtractionRules`.
  - DataEngine first extracts a product segment from the plugin's `id` using `AasIdExtractionRules` (split by separator, take element at configured index).
  - The extracted segment is then matched against `ShellTemplateMappings` patterns (regex, case-insensitive) to resolve `shellTemplateId`.
- A **ShellDescriptor template** from AAS Registry (`GET /shell-descriptors/{encodedTemplateId}`), providing the structural template including `assetKind`, endpoint protocolInformation, and `specificAssetIds` field structure (names, `semanticId`, `supplementalSemanticIds`, `externalSubjectId`).
- The final descriptor is assembled by overlaying plugin metadata values onto the AAS Registry template:
  - `id`, `idShort`, `globalAssetId` → from Plugin metadata
  - `assetKind` → from AAS Registry template
  - `specificAssetIds[].value` → from Plugin metadata
  - `specificAssetIds[]` name / `semanticId` / `externalSubjectId` → from AAS Registry template
  - `endpoints[].protocolInformation` → from AAS Registry template

### Shell Descriptor Creation Modes 

  - When a client calls `GET /shell-descriptors` or `GET /shell-descriptors/{aasIdentifier}`,
    DataEngine queries the **Plugin** for shell metadata.
    - For the list endpoint, it calls `GET /metadata/shells` (with optional `limit`/`cursor`).
    - For the single endpoint, it calls `GET /metadata/shells/{encodedAasIdentifier}` directly.
  - For each metadata item, DataEngine applies the configured **AasIdExtractionRules** to extract a
    product segment from the plugin `id`, then matches it against **ShellTemplateMappings** patterns
    to resolve `shellTemplateId`.
  - DataEngine fetches the **ShellDescriptor template** from **AAS Registry**
    (`GET /shell-descriptors/{encodedTemplateId}`), which supplies `assetKind`, endpoint
    `protocolInformation`, and `specificAssetIds` field structure.
  - DataEngine composes the final shell descriptor by merging Plugin metadata values with the
    AAS Registry template fields, and returns the computed descriptor(s) directly to the caller.

### Flow Diagram

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Plugin as Plugin Service
    participant Registry as AAS Registry

    alt GET /shell-descriptors (paginated list)
        Client->>DE: GET /shell-descriptors?limit=&cursor=
        DE->>Plugin: GET /metadata/shells?limit=&cursor=
        Plugin-->>DE: Shell metadata list<br/>(id, idShort, globalAssetId, specificAssetIds[])
    else GET /shell-descriptors/{aasIdentifier} (single)
        Client->>DE: GET /shell-descriptors/{aasIdentifier}
        DE->>Plugin: GET /metadata/shells/{encodedAasIdentifier}
        Plugin-->>DE: Single shell metadata<br/>(id, idShort, globalAssetId, specificAssetIds[])
        alt Plugin returns 404
            DE-->>Client: 404 Not Found
        end
    end

    loop For each metadata item
        DE->>DE: Apply AasIdExtractionRules on plugin id<br/>→ extract product segment
        DE->>DE: Match product segment against ShellTemplateMappings<br/>→ resolve shellTemplateId
        alt No mapping found for this id
            DE->>DE: Log error, skip item (list) / throw 404 (single)
        else shellTemplateId resolved
            DE->>Registry: GET /shell-descriptors/{encodedTemplateId}
            Registry-->>DE: ShellDescriptor template<br/>(assetKind, endpoints/protocolInformation,<br/>specificAssetIds structure:<br/>name, semanticId, supplementalSemanticIds, externalSubjectId)
            DE->>DE: Compose ShellDescriptor<br/>• id, idShort, globalAssetId → from Plugin metadata<br/>• assetKind → from AAS Registry template<br/>• specificAssetIds[].value → from Plugin metadata<br/>• specificAssetIds[] name / semanticId / externalSubjectId → from AAS Registry template<br/>• endpoints[].protocolInformation → from AAS Registry template
        end
    end

    alt List request
        DE->>DE: Apply cursor-based pagination
        DE-->>Client: 200 OK – paging_metadata + ShellDescriptor[]
    else Single request
        DE-->>Client: 200 OK – ShellDescriptor
    end
```

### Downstream Endpoints Used

- **Plugin Service**
  - `GET /metadata/shells` – to fetch paginated shell metadata for the list request.
  - `GET /metadata/shells/{encodedAasIdentifier}` – to fetch shell metadata for a single shell by ID.
- **AAS Registry**
  - `GET /shell-descriptors/{encodedTemplateId}` – to fetch the ShellDescriptor template (provides `assetKind`, `endpoints/protocolInformation`, and `specificAssetIds` field structure) used in descriptor composition.

### Authentication

DataEngine may communicate with external services such as:
- Plugin APIs
- AAS Registry APIs

If these target services require authentication (for example, OAuth bearer tokens, API keys, or other HTTP headers), DataEngine does not perform the authentication flow itself.

Instead, the required authentication headers are forwarded to each downstream service according to the configured `headerMappings`, which define which incoming headers should be forwarded and under what name.