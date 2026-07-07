### Purpose

The **AAS Repository** API provides access to complete **Asset Administration Shells** and their **asset information**. It ties together:
- Shell metadata (from registry / templates).
- Submodel references / descriptors.
- Populated submodel data fetched via the Submodel Repository and Plugin.

### Overview

The diagram below shows how the Data Engine serves all three AAS Repository endpoints. Every response is built on the fly — no shells are stored. The Data Engine always combines a **template** from the AAS Template Repository with live **asset metadata** from the Plugin.

```mermaid
flowchart LR
    Client(["AAS Viewer / Client"])
    DE["Data Engine\n(AAS Repository API)"]
    Repo["AAS Template Repository"]
    Plugin["Plugin Service"]

    Client -- "GET /shells/{id}" --> DE
    Client -- "GET /shells/{id}/asset-information" --> DE
    Client -- "GET /shells?assetIds=..." --> DE

    DE -- "GET /shells/{templateId}\n(shell template + submodel refs)" --> Repo
    DE -- "GET /metadata/assets/{id}\nGET /metadata/shells" --> Plugin
```

### Main Endpoints

#### Get Shell

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns the full **AssetAdministrationShell** object, including references to submodels.

#### Flow

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}
    DE->>DE: Apply AasIdExtractionRules on aasIdentifier<br/>→ extract asset reference (product ID)
    DE->>DE: Apply ShellTemplateMappings on asset reference<br/>→ resolve shellTemplateId
    alt No template mapping found
        DE-->>Client: 404 Not Found
    else Template resolved
        DE->>Repo: GET /shells/{shellTemplateId}
        Repo-->>DE: Shell template (idShort, submodel references, modelType)
        DE->>Plugin: GET /metadata/assets/{aasIdentifier}
        Plugin-->>DE: Asset information metadata<br/>(globalAssetId, specificAssetIds, defaultThumbnail)
        DE->>DE: Merge template + asset information<br/>• id constructed from aasIdentifier<br/>• assetInformation populated from Plugin<br/>• submodels list taken from template
        DE-->>Client: 200 OK – AssetAdministrationShell
    end
```

#### Example Response

```json
{
  "id": "https://example.com/ids/aas/1170_1160_3052_6568/test/aas",
  "assetInformation": {
    "assetKind": "Type",
    "globalAssetId": "https://example.com/ids/F/5350_5407_2522_6562",
    "specificAssetIds": [
      {
        "name": "SerialNumber",
        "value": "SN-FMABC1234-9804820",
        "externalSubjectId": {
          "type": "ExternalReference",
          "keys": [
            {
              "type": "GlobalReference",
              "value": "https://example.com/subjects/serial-number"
            }
          ]
        }
      }
    ],
    "defaultThumbnail": {
      "path": "https://example.com/share/img/10080308_DE.jpg",
      "contentType": "image/svg+xml"
    }
  },
  "submodels": [
    {
      "type": "ModelReference",
      "keys": [
        {
          "type": "Submodel",
          "value": "https://mm-software.com/submodel/1170_1160_3052_6568/Nameplate"
        }
      ]
    },
    {
      "type": "ModelReference",
      "keys": [
        {
          "type": "Submodel",
          "value": "https://mm-software.com/submodel/1170_1160_3052_6568/ContactInformation"
        }
      ]
    },
    {
      "type": "ModelReference",
      "keys": [
        {
          "type": "Submodel",
          "value": "https://mm-software.com/submodel/1170_1160_3052_6568/Reliability"
        }
      ]
    }
  ],
  "modelType": "AssetAdministrationShell"
}
```

#### Get Asset Information

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/asset-information`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns only the **assetInformation** section of the AAS.

#### Flow

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}/asset-information
    DE->>DE: Apply AasIdExtractionRules on aasIdentifier<br/>→ extract asset reference
    DE->>Repo: GET asset information template
    Repo-->>DE: Asset information template
    DE->>Plugin: GET /metadata/assets/{aasIdentifier}
    Plugin-->>DE: Asset metadata<br/>(globalAssetId, defaultThumbnail, specificAssetIds)
    DE->>DE: Selective replacement into template:<br/>• globalAssetId → always replaced with plugin value<br/>• defaultThumbnail → replaced only when plugin returns non-empty path AND contentType<br/>• all other fields → kept from template unchanged
    DE-->>Client: 200 OK – AssetInformation
```

#### Example Response

```json
{
  "assetKind": "Type",
  "globalAssetId": "https://example.com/ids/F/5350_5407_2522_6562",
  "specificAssetIds": [
    {
      "name": "SerialNumber",
      "value": "SN-FMABC1234-9804820",
      "externalSubjectId": {
        "type": "ExternalReference",
        "keys": [
          {
            "type": "GlobalReference",
            "value": "https://example.com/subjects/serial-number"
          }
        ]
      }
    }
  ],
  "defaultThumbnail": {
    "path": "https://example.com/share/img/10080308_DE.jpg",
    "contentType": "image/svg+xml"
  }
}
```

#### Get Shells by Asset IDs

- **Method:** `GET`
- **Route:** `/shells`
- **Query parameters:**
  - `assetIds` *(string[], optional)* – One or more base64url-encoded `SpecificAssetId` JSON objects. Each value decodes to a JSON object with at least `name` and `value` fields.
  - `limit` *(int, optional)* – Maximum number of shells to return per page.
  - `cursor` *(string, optional)* – Cursor for pagination.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of full **AssetAdministrationShell** objects whose asset IDs match the given filters.
  - `400 Bad Request` – If any `assetIds` value cannot be decoded or the decoded object is missing required fields.
  - `501 Not Implemented` – If the plugin does not support asset ID search (`hasAssetIdSearch: false`).

#### Flow

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells?assetIds=base64url(SpecificAssetId)&limit=&cursor=
    DE->>DE: Check plugin manifest (hasAssetIdSearch)
    alt hasAssetIdSearch: false or absent
        DE-->>Client: 501 Not Implemented
    else hasAssetIdSearch: true
        DE->>DE: Base64url-decode & parse each assetIds value<br/>→ SpecificAssetId { name, value }
        alt Decode failure or missing name / value
            DE-->>Client: 400 Bad Request
        else All assetIds valid
            DE->>Plugin: GET /metadata/shells<br/>(header: aastwinengine-assetids = SpecificAssetId[])
            Plugin-->>DE: Matching shell descriptors<br/>(id, idShort, globalAssetId, specificAssetIds)
            loop For each shell descriptor
                DE->>DE: Resolve shellTemplateId via ShellTemplateMappings
                DE->>Repo: GET /shells/{shellTemplateId}
                Repo-->>DE: Shell template (structure, submodel refs, specificAssetIds schema)
                DE->>DE: Compose shell:<br/>• id, idShort, globalAssetId → from Plugin<br/>• specificAssetId values → replaced by Plugin value where name matches<br/>  (and externalSubjectId matches when present in template)<br/>• submodel refs & structure → from template
                Note over DE: Shell skipped with warning if template not found
            end
            DE->>DE: Apply cursor-based pagination
            DE-->>Client: 200 OK – paging_metadata + AssetAdministrationShell[]
        end
    end
```

#### Example Response

```json
{
  "paging_metadata": {
    "cursor": null
  },
  "result": [
    {
      "id": "https://example.com/ids/aas/1170_1160_3052_6568",
      "idShort": "SensorWeatherStationExample",
      "assetInformation": {
        "assetKind": "Instance",
        "globalAssetId": "https://example.com/ids/F/5350_5407_2522_6562",
        "specificAssetIds": [
          { "name": "serialNumber", "value": "SN-4711" }
        ]
      },
      "submodels": [],
      "modelType": "AssetAdministrationShell"
    }
  ]
}
```

**How it works:**

1. Each `assetIds` query parameter value is base64url-decoded and parsed as a `SpecificAssetId` JSON object.
2. The decoded filters are passed to the plugin via the `aastwinengine-assetids` header on `GET /metadata/shells`.
3. The plugin returns matching shell descriptors.
4. DataEngine fetches the shell template for each result and fills it with the returned metadata (id, idShort, globalAssetId, specificAssetIds).
5. Shells whose templates cannot be loaded are skipped with a warning.
6. The assembled shells are returned with cursor-based pagination.

> **Note:** This endpoint requires the plugin to have `hasAssetIdSearch: true` in its manifest. If the capability is absent, `501 Not Implemented` is returned.

---

### Shell Retrieval Flow

When a client (for example an AAS Viewer) calls `GET /shells/{shellIdentifier}`, DataEngine does **not** return a stored shell. Instead it
**constructs the shell on the fly** based on configuration, templates and Plugin metadata:

1. **Extract Asset Reference**  
   DataEngine applies configured `AasIdExtractionRules` to the incoming `shellIdentifier` (Strategy, separator, index, ValidationPattern) to derive an internal asset reference.

2. **Resolve Shell Template**  
   Using configured shell template mapping rules, DataEngine resolves which
   **shell template** to use. That template lives in the **AAS Template Repository** and typically contains submodel references.

3. **Fetch Template & Asset Metadata**  
   DataEngine:
   - Calls the Template Repository to fetch the shell template by `templateId`.
   - Calls the Plugin service (for example `GET /metadata/assets/{shellIdentifier}`) to retrieve **assetInformation metadata** for that shell.

4. **Assemble Shell**  
   DataEngine merges **template + asset information** into a complete `AssetAdministrationShell` JSON and returns it on `/shells/{shellIdentifier}`.

This allows you to define lightweight, reusable **shell templates** (with just submodel names/semanticIds) in the template repository, while all
runtime-specific data (asset information and submodel contents) comes from the Plugin.

### Template Requirements

- Template shells must be defined in the template repository with:
  - Proper references to their template submodels.
  - Correct semantic IDs for cross-linking.
- DataEngine then uses these to build a full runtime AAS by combining:
  - Populated submodels that were filled using Plugin data.

### Template Repository Endpoints Used

DataEngine typically uses endpoints:

- `GET /shells/{templateAasId}` – to get the template shell.

---