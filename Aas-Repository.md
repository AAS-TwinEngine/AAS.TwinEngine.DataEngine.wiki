### Purpose

The **AAS Repository** API provides access to complete **Asset Administration Shells** and their **asset information**. It ties together:
- Shell metadata (from registry / templates).
- Submodel references / descriptors.
- Populated submodel data fetched via the Submodel Repository and Plugin.

## Main Endpoints

### Get Shell by ID

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns the full **AssetAdministrationShell** object, including references to submodels.
  - `400 Bad Request` – The provided `aasIdentifier` is invalid.
  - `404 Not Found` – No shell found for the given identifier.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get Shell by ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}
    DE->>DE: Apply AasIdExtractionRules on aasIdentifier<br/>Extract asset reference (product ID)
    DE->>DE: Apply ShellTemplateMappings on asset reference<br/>Resolve shellTemplateId

    alt No template mapping found
        DE-->>Client: 404 Not Found
    else Template resolved
        DE->>Repo: GET /shells/{shellTemplateId}
        Repo-->>DE: Shell template<br/>(idShort, submodel references, modelType)

        DE->>Plugin: GET /metadata/shells/{aasIdentifier}
        Plugin-->>DE: Asset information metadata<br/>(globalAssetId,idshort, specificAssetIds, defaultThumbnail)

        DE->>DE: Merge template with asset information<br/>• Construct id from aasIdentifier<br/>• Populate assetInformation from plugin metadata<br/>• Copy submodels from template

        DE-->>Client: 200 OK – AssetAdministrationShell
    end
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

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

</details>

---

### Get Asset Information

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/asset-information`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns only the **assetInformation** section of the AAS.
  - `400 Bad Request` – The provided `aasIdentifier` is invalid.
  - `404 Not Found` – No asset information found for the given identifier.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get Asset Information

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}/asset-information
    DE->>DE: Apply AasIdExtractionRules on aasIdentifier<br/>Extract asset reference
    DE->>Repo: GET asset information template
    Repo-->>DE: Asset information template
    DE->>Plugin: GET /metadata/assets/{aasIdentifier}
    Plugin-->>DE: Asset metadata<br/>(globalAssetId, defaultThumbnail, specificAssetIds)
    DE->>DE: Selective replacement into template<br/>• globalAssetId → always replaced with plugin value<br/>• defaultThumbnail → replaced only when plugin returns non-empty path and contentType<br/>• All other fields → kept from template unchanged
    DE-->>Client: 200 OK – AssetInformation
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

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

</details>

---

### Get Shells 

- **Method:** `GET`
- **Route:** `/shells`
- **Query parameters:**
  - `assetIds` *(string[], optional)* – One or more base64url-encoded `SpecificAssetId` JSON objects. Each value decodes to a JSON object with at least `name` and `value` fields.
  - `idShort` *(string, optional)* – Plain text string to filter by the shell's `idShort`.
  - `limit` *(int, optional)* – Maximum number of shells to return per page.
  - `cursor` *(string, optional)* – Cursor for pagination.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of full **AssetAdministrationShell** objects whose asset IDs and/or idShort match the given filters.
  - `400 Bad Request` – If any `assetIds` value cannot be decoded or the decoded object is missing required fields.
  - `400 Bad Request` – The provided `limit` or `cursor` is invalid.
  - `501 Not Implemented` – If the plugin does not support asset ID search (`hasAssetIdSearch: false`).
  - `500 Internal Server Error` – Unexpected server error.

> **Note:** This endpoint requires the plugin to have `hasAssetIdSearch: true` in its manifest. If the capability is absent, `501 Not Implemented` is returned.

#### Flow Diagram - Get Shells by Asset IDs

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Repo as AAS Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells?assetIds=base64url(SpecificAssetId)&idShort=idShort&limit=&cursor=
    DE->>DE: Check plugin manifest (hasAssetIdSearch)

    alt hasAssetIdSearch: false or absent
        DE-->>Client: 501 Not Implemented
    else hasAssetIdSearch: true
        DE->>DE: Base64url-decode & parse each assetIds value (if present)<br/>→ SpecificAssetId { name, value }

        alt Decode failure or missing name/value
            DE-->>Client: 400 Bad Request
        else All assetIds valid (or none provided)
            DE->>Plugin: GET /metadata/shells<br/>Headers: aastwinengine-assetids=SpecificAssetId[], aastwinengine-idshort=idShort

            Plugin-->>DE: Matching shell descriptors<br/>(id, idShort, globalAssetId, specificAssetIds)

            loop For each shell descriptor
                DE->>DE: Resolve shellTemplateId via ShellTemplateMappings

                DE->>Repo: GET /shells/{shellTemplateId}
                Repo-->>DE: Shell template<br/>(structure, submodel refs, specificAssetIds schema)

                DE->>DE: Compose shell<br/>• id, idShort, globalAssetId → Plugin<br/>• specificAssetId values → replace matching template values<br/>• Submodel references & structure → template

                Note over DE: Skip shell and log a warning if no matching template is found.
            end

            DE->>DE: Apply cursor-based pagination
            DE-->>Client: 200 OK – paging_metadata + AssetAdministrationShell[]
        end
    end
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
    {
      "idShort": "Product1",
      "id": "https://mm-software.com/ids/aas/000-001",
      "assetInformation": {
        "assetKind": "Instance",
        "globalAssetId": "https://mm-software.com/ids/assets/000-001",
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
          },
          {
            "name": "BatchId",
            "value": "BATCH-2022-001",
            "externalSubjectId": {
              "type": "ExternalReference",
              "keys": [
                {
                  "type": "GlobalReference",
                  "value": "https://example.com/subjects/batch-id"
                }
              ]
            }
          },
          {
            "name": "LotNumber",
            "value": "LOT-DE-77881",
            "externalSubjectId": {
              "type": "ExternalReference",
              "keys": [
                {
                  "type": "GlobalReference",
                  "value": "https://example.com/subjects/lot-number"
                }
              ]
            }
          }
        ]
      },
      "submodels": [
        {
          "type": "ModelReference",
          "keys": [
            {
              "type": "Submodel",
              "value": "https://mm-software.com/submodel/000-001/Nameplate"
            }
          ]
        },
        {
          "type": "ModelReference",
          "keys": [
            {
              "type": "Submodel",
              "value": "https://mm-software.com/submodel/000-001/MaintenanceInstructions"
            }
          ]
        },
        {
          "type": "ModelReference",
          "keys": [
            {
              "type": "Submodel",
              "value": "https://mm-software.com/submodel/000-001/TechnicalData"
            }
          ]
        },
        {
          "type": "ModelReference",
          "keys": [
            {
              "type": "Submodel",
              "value": "https://mm-software.com/submodel/000-001/CarbonFootprint"
            }
          ]
        },
        {
          "type": "ModelReference",
          "keys": [
            {
              "type": "Submodel",
              "value": "https://mm-software.com/submodel/000-001/HandoverDocumentation"
            }
          ]
        }
      ],
      "modelType": "AssetAdministrationShell"
    }
  ]
}
```

</details>

---


### Get Asset Thumbnail

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/asset-information/thumbnail`
- **Route parameters:**
  - `aasIdentifier` _(string, required)_ – The Asset Administration Shell identifier (UTF8-BASE64-URL-encoded).
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns the asset thumbnail as a file response.
  - `400 Bad Request` – The provided `aasIdentifier` is invalid.
  - `404 Not Found` – No thumbnail is available for the given shell.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get Asset Thumbnail

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Plugin as Plugin Service
    participant ExternalFile as External Thumbnail URL

    Client->>DE: GET /shells/{aasIdentifier}/asset-information/thumbnail
    DE->>Plugin: GET /metadata/assets/{encodedAasIdentifier}
    Plugin-->>DE: Asset information with defaultThumbnail.Path URL
    DE->>DE: Validate absolute HTTP/HTTPS thumbnail URL
    DE->>ExternalFile: GET thumbnail URL
    ExternalFile-->>DE: Thumbnail content
    DE-->>Client: 200 OK - thumbnail file
```

---

### Get Submodel by AAS ID

> **Implementation Note**
> After AAS/submodel ownership validation, this endpoint delegates to the same Submodel Repository processing path as `GET /submodels/{submodelIdentifier}` (template resolution + plugin data fetch + template population).

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/submodels/{submodelIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell’s unique id (UTF8-BASE64-URL-encoded).
  - `submodelIdentifier` *(string, required)* – The Submodel’s unique id (UTF8-BASE64-URL-encoded).
- **Query parameters:**
  - `level` *(enum, optional)* – Determines the structural depth of the respective resource content. Default: `deep`.
  - `extent` *(enum, optional)* – Determines to which extent the resource is being serialized. Default: `withoutBlobValue`.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns the requested **Submodel**.
  - `400 Bad Request` – Invalid identifier or query parameters.
  - `404 Not Found` – The submodel does not exist or is not referenced by the specified shell.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get Submodel by AAS ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant AasRepo as AAS Template Repository (superpath)
    participant SubRepo as Submodel Template Repository
  participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}/submodels/{submodelIdentifier}?level=&extent=
    DE->>DE: Decode aasIdentifier + submodelIdentifier
    DE->>AasRepo: Validate submodel belongs to shell

    alt Submodel not referenced by shell
        DE-->>Client: 404 Not Found
    else Submodel is valid for shell
        DE->>SubRepo: GET /submodels/{submodelIdentifier}?level=&extent=
      Note over DE,SubRepo: Delegates to same flow as GET /submodels/{submodelIdentifier}
      DE->>DE: Resolve templateId via regex mapping rules

      alt Template not found in delegated flow
        DE-->>Client: 404 Not Found
      else Template resolved
        DE->>Plugin: POST /data/{submodelIdentifier}
        Plugin-->>DE: Live semantic values
        DE->>DE: Fill template with values, set SubmodelKind to Instance
      end
        DE-->>Client: 200 OK – Submodel
    end
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

```json
{
  "idShort": "Nameplate",
  "id": "https://mm-software.com/submodel/1170_1160_3052_6568/Nameplate",
  "submodelElements": []
}
```

</details>

---

### Get All Submodel Elements by AAS ID

> **Implementation Note**
> After ownership validation, this endpoint delegates to the same logic as `GET /submodels/{submodelIdentifier}/submodel-elements`.

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell’s unique id (UTF8-BASE64-URL-encoded).
  - `submodelIdentifier` *(string, required)* – The Submodel’s unique id (UTF8-BASE64-URL-encoded).
- **Query parameters:**
  - `limit` *(int, optional)* – The maximum number of elements in the response array.
  - `cursor` *(string, optional)* – Paging cursor for fetching the next page.
  - `level` *(enum, optional)* – Determines the structural depth of the respective resource content. Default: `deep`.
  - `extent` *(enum, optional)* – Determines to which extent the resource is being serialized. Default: `withoutBlobValue`.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of **SubmodelElement** objects.
  - `400 Bad Request` – Invalid identifiers or query parameters.
  - `404 Not Found` – Submodel not found for the specified shell.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get All Submodel Elements by AAS ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant AasRepo as AAS Template Repository (superpath)
    participant SubRepo as Submodel Template Repository
    participant Plugin as Plugin Service
    Client->>DE: GET /shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements?limit=&cursor=&level=&extent=
    DE->>DE: Decode aasIdentifier + submodelIdentifier
    DE->>AasRepo: Validate submodel belongs to shell
    alt Submodel not referenced by shell
      DE-->>Client: 404 Not Found
    else Submodel is valid for shell
      DE->>SubRepo: GET /submodels/{submodelIdentifier}/submodel-elements?limit=&cursor=&level=&extent=
      SubRepo-->>DE: Paged submodel element response
      DE->>Plugin: POST /data/{submodelIdentifier}
      Plugin-->>DE: Live semantic values
      DE-->>Client: 200 OK – paging_metadata + SubmodelElement[]
    end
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
    {
      "idShort": "ManufacturerName",
      "modelType": "Property",
      "valueType": "xs:string",
      "value": "MM Software"
    }
  ]
}
```

</details>

---

### Get Submodel Element by AAS ID

> **Implementation Note**
> After ownership validation, this endpoint delegates to the same logic as `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}`.

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements/{idShortPath}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell’s unique id (UTF8-BASE64-URL-encoded).
  - `submodelIdentifier` *(string, required)* – The Submodel’s unique id (UTF8-BASE64-URL-encoded).
  - `idShortPath` *(string, required)* – IdShort path to the target submodel element (dot-notation).
- **Query parameters:**
  - `level` *(enum, optional)* – Determines the structural depth of the respective resource content. Default: `deep`.
  - `extent` *(enum, optional)* – Determines to which extent the resource is being serialized. Default: `withoutBlobValue`.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns the requested **SubmodelElement**.
  - `400 Bad Request` – Invalid identifiers or `idShortPath`.
  - `404 Not Found` – Submodel/submodel element not found for the specified shell.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get Submodel Element by AAS ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant AasRepo as AAS Template Repository (superpath)
    participant SubRepo as Submodel Template Repository
    participant Plugin as Plugin Service

    Client->>DE: GET /shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements/{idShortPath}?level=&extent=
    DE->>DE: Decode identifiers and validate idShortPath
    DE->>AasRepo: Validate submodel belongs to shell

    alt Submodel not referenced by shell
        DE-->>Client: 404 Not Found
    else Submodel is valid for shell
      DE->>SubRepo: GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}?level=&extent=
      SubRepo-->>DE: Resolved submodel element
      DE->>Plugin: POST /data/{submodelIdentifier}
      Plugin-->>DE: Scoped live semantic values
      DE-->>Client: 200 OK – SubmodelElement
    end
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

```json
{
  "idShort": "ManufacturerName",
  "modelType": "Property",
  "valueType": "xs:string",
  "value": "MM Software"
}
```

</details>

---

### Get Submodel Element Attachment by AAS ID

- **Method:** `GET`
- **Route:** `/shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/attachment`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell’s unique id (UTF8-BASE64-URL-encoded).
  - `submodelIdentifier` *(string, required)* – The Submodel’s unique id (UTF8-BASE64-URL-encoded).
  - `idShortPath` *(string, required)* – IdShort path to the target submodel element.
- **Request body:** None

- **Responses:**
  - `200 OK` – Returns the file attachment.
  - `400 Bad Request` – Invalid route parameters.
  - `404 Not Found` – The shell, submodel, or file element was not found.
  - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get a File Attachment through an AAS

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant SubmodelRepo as Submodel Repository flow
    participant ExternalFile as External File URL

    Client->>DE: GET /shells/{aasIdentifier}/submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/attachment
    DE->>SubmodelRepo: Resolve File element at {idShortPath}
    SubmodelRepo-->>DE: File element with external Value URL
    DE->>DE: Validate absolute HTTP/HTTPS file URL
    DE->>ExternalFile: GET file URL
    ExternalFile-->>DE: File content
    DE-->>Client: 200 OK - file attachment
```

### Downstream Endpoints Used

- **Plugin Service**
  - `GET /metadata/shells` – to fetch paginated shell metadata for the list request.
  - `GET /metadata/shells/{encodedAasIdentifier}` – to fetch shell metadata for a single shell by ID.
- **AAS Template Repository**
  - `GET /shells/{encodedTemplateId}` – to fetch the Shell template.
- **Submodel Repository**
  - `GET /submodels/{submodelIdentifier}` – used by the superpath submodel endpoint.
  - `GET /submodels/{submodelIdentifier}/submodel-elements` – used by the superpath submodel-elements endpoint.
  - `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}` – used by the superpath single submodel-element endpoint.
- **Plugin Service**
  - `POST /data/{submodelIdentifier}` – invoked by DataEngine during submodel/submodel-element resolution to retrieve live semantic values.

> **Note**
> The attachment superpath route placeholder is documented above, but the corresponding DataEngine controller route is not yet exposed in this codebase version.

---

### Template Requirements

- Template shells must be defined in the template repository with:
  - Proper references to their template submodels.
  - Correct semantic IDs for cross-linking.
- DataEngine then uses these to build a full runtime AAS by combining:
  - Populated submodels that were filled using Plugin data.

---