### Purpose

The **Discovery** feature allows clients to discover Asset Administration Shells by their asset identifiers without knowing the AAS IDs upfront. DataEngine delegates the actual filtering to the Plugin.

---

#### Prerequisites

The Plugin must declare `hasAssetIdSearch: true` in its manifest capabilities. If this flag is absent or `false` in all plugin, the endpoint returns `501 Not Implemented` immediately without contacting the Plugin.

```json
{
  "capabilities": {
    "hasAssetIdSearch": true
  }
}
```

---

## Main Endpoints

### POST /lookup/shellsByAssetLink

Returns a paginated list of **AAS ID strings** that match the provided asset links.

- **Method:** `POST`
- **Route:** `/lookup/shellsByAssetLink`
- **Query parameters:**
  - `limit` *(int, optional)* – Maximum number of results per page.
  - `cursor` *(string, optional)* – Pagination cursor from a previous response.
- **Request body:** JSON array of `AssetLink` objects.

```json
[
  { "name": "serialNumber", "value": "SN-4711" },
  { "name": "batchId",      "value": "B-0042"  }
]
```

**AssetLink field constraints:**

| Field   | Type   | Max Length | Required |
|---------|--------|-----------|----------|
| `name`  | string | 64        | yes      |
| `value` | string | 2048      | yes      |

- **Responses:**
  - `200 OK` – Returns matching AAS IDs with pagination metadata.
  - `400 Bad Request` – If the request body is empty, or any `name`/`value` violates length constraints.
  - `501 Not Implemented` – If the plugin does not support asset ID search.
  - `500 Internal Server Error` – Returned on unexpected processing failures.
  - `404 Not Found` – Returned when `AssetLink` provided but no matching shell is configured.

### Flow Diagram - POST /lookup/shellsByAssetLink

```mermaid
sequenceDiagram
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: POST /lookup/shellsByAssetLink  [AssetLink[]]

    DataEngine->>DataEngine: Validate request body & pagination params
    DataEngine->>DataEngine: Convert AssetLink[] → SpecificAssetId filters
    DataEngine->>DataEngine: Check hasAssetIdSearch capability (Return 501 if false)
    DataEngine->>DataEngine: Serialize filters → JSON header

    DataEngine->>Plugin: GET /metadata/shells + aastwinengine-assetids header

    Plugin-->>DataEngine: Return metadata/shells

    DataEngine->>DataEngine: Extract AAS IDs from metadata->shells
    DataEngine->>DataEngine: Apply cursor-based pagination

    DataEngine-->>Client: Response:{ paging_metadata, result: [aasId1, aasId2] }
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

```json
{
  "paging_metadata": {
    "cursor": null
  },
  "result": [
    "https://example.com/ids/aas/1170_1160_3052_6568"
  ]
}
```

</details>

---

### GET /lookup/shells/{aasIdentifier}

Returns a list of specific asset identifiers based on an Asset Administration Shell identifier.

- **Method:** `GET`
- **Route:** `/lookup/shells/{aasIdentifier}`
- **Path parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell’s unique ID (UTF8-BASE64-URL-encoded).
- **Responses:**
  - `200 OK` – Returns the list of specific asset identifiers for the shell.
  - `400 Bad Request` – If the AAS identifier format is invalid.
  - `404 Not Found` – If the shell is not found, or it contains no specific asset identifiers.

```json
[
  {
    "name": "serialNumber",
    "value": "SN-4711"
  },
  {
    "name": "batchId",
    "value": "B-0042"
  }
]
```

### Flow Diagram - GET /lookup/shells/{aasIdentifier}

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: GET /lookup/shells/{aasIdentifier}
    DataEngine->>DataEngine: Decode Base64Url aasIdentifier

    DataEngine->>DataEngine: Fetch shell template from AAS Template Repository
    DataEngine->>DataEngine: Fetch AssetInformation template from AAS Template Repository

    DataEngine->>Plugin: GET /metadata/shells/{encodedAasIdentifier}
    Plugin-->>DataEngine: ShellDescriptor (with AssetInformation data)

    DataEngine->>DataEngine: Fill AssetInformation template with plugin data

    alt Shell not found
        DataEngine-->>Client: 404 Not Found
    else SpecificAssetIds is null or empty
        DataEngine-->>Client: 404 Not Found
    else
        DataEngine-->>Client: 200 OK – SpecificAssetId[]
    end
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

```json
[
  {
    "name": "SerialNumber",
    "value": "SN-FMABC1234-9804820",
    "externalSubjectId": {
      "type": "ExternalReference",
      "referredSemanticId": null,
      "keys": [
        {
          "type": "GlobalReference",
          "value": "https://example.com/subjects/serial-number"
        }
      ]
    },
    "semanticId": null,
    "supplementalSemanticIds": null
  },
  {
    "name": "BatchId",
    "value": "BATCH-2022-001",
    "externalSubjectId": {
      "type": "ExternalReference",
      "referredSemanticId": null,
      "keys": [
        {
          "type": "GlobalReference",
          "value": "https://example.com/subjects/batch-id"
        }
      ]
    },
    "semanticId": null,
    "supplementalSemanticIds": null
  },
  {
    "name": "LotNumber",
    "value": "LOT-DE-77881",
    "externalSubjectId": {
      "type": "ExternalReference",
      "referredSemanticId": null,
      "keys": [
        {
          "type": "GlobalReference",
          "value": "https://example.com/subjects/lot-number"
        }
      ]
    },
    "semanticId": null,
    "supplementalSemanticIds": null
  }
]
```

</details>

### Downstream Endpoints Used

- **Plugin Service**
  - `GET /metadata/shells` – to fetch paginated shell metadata for the list request.
  - `GET /metadata/shells/{encodedAasIdentifier}` – to fetch shell metadata for a single shell by ID.
- **AAS Registry**
  - `GET /shells/{encodedTemplateId}` – to fetch the Shell template.