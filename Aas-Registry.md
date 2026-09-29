### Purpose

The **AAS Registry** API exposes **Shell Descriptors**. It allows clients to:

- Discover which **Asset Administration Shells** exist.
- Retrieve descriptors for specific shells.

## Main Endpoints

### Get ShellDescriptors

Returns all Asset Administration Shell Descriptions

- **Method:** `GET`
- **Route:** `/shell-descriptors`
- **Query parameters:**
  - `limit` _(int, optional)_ – The maximum number of elements in the response array.
  - `cursor` _(string, optional)_ – Paging cursor for fetching the next page.
  - `assetKind` _(AssetKind, optional)_ – Filters descriptors by asset kind: `Instance` or `Type`.
  - `assetType` _(string, optional)_ – UTF8-BASE64-URL-encoded asset type used to filter descriptors.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of **ShellDescriptor** objects.
  - `400 Bad Request` – The provided `limit` or `cursor` is invalid.
  - `404 Not Found` – No shell descriptors could be found.
  - `500 Internal Server Error` – Unexpected server error.

### Flow Diagram - Get ShellDescriptors

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Plugin as Plugin Service
    participant Registry as AAS Template Registry

    Client->>DE: GET /shell-descriptors?limit=&cursor=&assetKind=&assetType=
    DE->>Plugin: GET /metadata/shells?limit=&cursor=
    Plugin-->>DE: Shell metadata list<br/>(id, idShort, globalAssetId, specificAssetIds[])

    loop For each metadata item
        DE->>DE: Apply AasIdExtractionRules on plugin id<br/>→ extract product segment
        DE->>DE: Match product segment against ShellTemplateMappings<br/>→ resolve shellTemplateId
        alt No mapping found
            DE->>DE: Log warning, skip item
        else shellTemplateId resolved
            DE->>Registry: GET /shell-descriptors/{encodedTemplateId}
            Registry-->>DE: ShellDescriptor template<br/>(assetKind, endpoints/protocolInformation,<br/>specificAssetIds structure)
            DE->>DE: Compose ShellDescriptor<br/>• id, idShort, globalAssetId → Plugin metadata<br/>• assetKind → AAS Registry template<br/>• specificAssetIds[].value → Plugin metadata<br/>• specificAssetIds[] name/semanticId/externalSubjectId → AAS Registry template<br/>• endpoints[].protocolInformation → AAS Registry template
        end
    end

    DE-->>Client: 200 OK – paging_metadata + ShellDescriptor[]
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
          "externalSubjectId": {
            "type": "ExternalReference",
            "referredSemanticId": null,
            "keys": [
              {
                "type": "GlobalReference",
                "value": "https://example.com/subjects/serial-number"
              }
            ]
          }
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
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
          }
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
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
          }
        }
      ],
      "submodelDescriptors": [
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-001/Nameplate",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9OYW1lcGxhdGU",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-001/MaintenanceInstructions",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9NYWludGVuYW5jZUluc3RydWN0aW9ucw",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-001/TechnicalData",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9UZWNobmljYWxEYXRh",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-001/CarbonFootprint",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9DYXJib25Gb290cHJpbnQ",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-001/HandoverDocumentation",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9IYW5kb3ZlckRvY3VtZW50YXRpb24",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        }
      ]
    },
    {
      "description": null,
      "displayName": null,
      "extensions": null,
      "administration": null,
      "assetKind": "Instance",
      "assetType": "ElectronicDevice",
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
          "externalSubjectId": {
            "type": "ExternalReference",
            "referredSemanticId": null,
            "keys": [
              {
                "type": "GlobalReference",
                "value": "https://example.com/subjects/serial-number"
              }
            ]
          }
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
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
          }
        },
        {
          "semanticId": null,
          "supplementalSemanticIds": null,
          "name": "LotNumber",
          "value": "LOT-IN-77882",
          "externalSubjectId": {
            "type": "ExternalReference",
            "referredSemanticId": null,
            "keys": [
              {
                "type": "GlobalReference",
                "value": "https://example.com/subjects/lot-number"
              }
            ]
          }
        }
      ],
      "submodelDescriptors": [
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-002/Nameplate",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMi9OYW1lcGxhdGU",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-002/MaintenanceInstructions",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMi9NYWludGVuYW5jZUluc3RydWN0aW9ucw",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-002/TechnicalData",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMi9UZWNobmljYWxEYXRh",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-002/CarbonFootprint",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMi9DYXJib25Gb290cHJpbnQ",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        },
        {
          "description": null,
          "displayName": null,
          "extensions": null,
          "administration": null,
          "idShort": null,
          "id": "https://mm-software.com/submodel/000-002/HandoverDocumentation",
          "semanticId": null,
          "supplementalSemanticId": null,
          "endpoints": [
            {
              "interface": "SUBMODEL-3.0",
              "protocolInformation": {
                "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMi9IYW5kb3ZlckRvY3VtZW50YXRpb24",
                "endpointProtocol": "http",
                "endpointProtocolVersion": null,
                "subprotocol": null,
                "subprotocolBody": null,
                "subprotocolBodyEncoding": null,
                "securityAttributes": null
              }
            }
          ]
        }
      ]
    }
  ]
}
```

</details>

---

### Get ShellDescriptor by ID

Returns a specific Asset Administration Shell Descriptor

- **Method:** `GET`
- **Route:** `/shell-descriptors/{aasIdentifier}`
- **Route parameters:**
  - `aasIdentifier` _(string, required)_ – The Asset Administration Shell’s unique id (UTF8-BASE64-URL-encoded)
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a single **ShellDescriptor**.
  - `400 Bad Request` – The provided `aasIdentifier` is invalid.
  - `404 Not Found` – No shell descriptor found for the given identifier.
  - `500 Internal Server Error` – Unexpected server error.

### Flow Diagram - Get ShellDescriptor by ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Plugin as Plugin Service
    participant Registry as AAS Template Registry

    Client->>DE: GET /shell-descriptors/{aasIdentifier}
    DE->>Plugin: GET /metadata/shells/{encodedAasIdentifier}

    alt Plugin returns 404
        DE-->>Client: 404 Not Found
    else Plugin returns metadata
        Plugin-->>DE: Single shell metadata<br/>(id, idShort, globalAssetId, AssetKind, AssetType specificAssetIds[])
        DE->>DE: Apply AasIdExtractionRules on plugin id<br/>→ extract product segment
        DE->>DE: Match product segment against ShellTemplateMappings<br/>→ resolve shellTemplateId
        alt No mapping found
            DE-->>Client: 404 Not Found
        else shellTemplateId resolved
            DE->>Registry: GET /shell-descriptors/{encodedTemplateId}
            Registry-->>DE: ShellDescriptor template<br/>(assetKind, endpoints/protocolInformation,<br/>specificAssetIds structure)
            DE->>DE: Compose ShellDescriptor<br/>• id, idShort, globalAssetId, AssetKind, AssetType → Plugin metadata<br/>• specificAssetIds[].value → Plugin metadata<br/>• specificAssetIds[] name/semanticId/externalSubjectId → AAS Registry template<br/>• endpoints[].protocolInformation → AAS Registry template
            DE-->>Client: 200 OK – ShellDescriptor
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
```

</details>

---
### Get All Submodel Descriptors by AAS ID

> **Implementation Note**
> For each validated submodel reference, this endpoint delegates to the same Submodel Registry processing path as `GET /submodel-descriptors/{submodelIdentifier}`.

Returns all Submodel Descriptors referenced by a specific Asset Administration Shell.

- **Method:** `GET`
- **Route:** `/shell-descriptors/{aasIdentifier}/submodel-descriptors`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell's unique id (UTF8-BASE64-URL-encoded)
- **Query parameters:**
  - `limit` *(int, optional)* – The maximum number of elements in the response array.
  - `cursor` *(string, optional)* – Paging cursor for fetching the next page.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paginated list of **SubmodelDescriptor** objects.
  - `400 Bad Request` – The provided `aasIdentifier`, `limit`, or `cursor` is invalid.
  - `404 Not Found` – No submodel descriptors found for the given shell.
  - `500 Internal Server Error` – Unexpected server error.

### Flow Diagram - Get All Submodel Descriptors by AAS ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant AasRepo as AAS Repository (superpath)
    participant SubReg as Submodel Registry

    Client->>DE: GET /shell-descriptors/{aasIdentifier}/submodel-descriptors?limit=&cursor=
    DE->>AasRepo: Resolve submodel refs for shell
    AasRepo-->>DE: Submodel references list

    loop For each unique submodel reference
        DE->>DE: Validate submodel belongs to requested AAS
        DE->>SubReg: GET /submodel-descriptors/{submodelIdentifier}
        SubReg-->>DE: SubmodelDescriptor
    end

    DE->>DE: Apply cursor-based pagination
    DE-->>Client: 200 OK – paging_metadata + SubmodelDescriptor[]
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
      "description": [
        {
          "language": "en",
          "text": "Contains the nameplate information attached to the product"
        }
      ],
      "displayName": null,
      "extensions": null,
      "administration": {
        "embeddedDataSpecifications": null,
        "version": "3",
        "revision": "0",
        "creator": null,
        "templateId": "https://admin-shell.io/idta-02006-3-0"
      },
      "idShort": "Nameplate",
      "id": "https://mm-software.com/submodel/000-001/Nameplate",
      "semanticId": {
        "type": "ExternalReference",
        "referredSemanticId": null,
        "keys": [
          {
            "type": "GlobalReference",
            "value": "https://admin-shell.io/idta/nameplate/3/0/Nameplate"
          }
        ]
      },
      "supplementalSemanticId": null,
      "endpoints": [
        {
          "interface": "SUBMODEL-3.0",
          "protocolInformation": {
            "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9OYW1lcGxhdGU",
            "endpointProtocol": "http",
            "endpointProtocolVersion": null,
            "subprotocol": null,
            "subprotocolBody": null,
            "subprotocolBodyEncoding": null,
            "securityAttributes": null
          }
        }
      ]
    },
    {
      "description": [
        {
          "language": "de",
          "text": "Submodell zur Übermittlung aller wartungsrelevanten Informatationen"
        },
        {
          "language": "en",
          "text": "The Submodel defines a set of maintenance instructions and additional details, files or documents related to the maintenance of an asset"
        }
      ],
      "displayName": null,
      "extensions": null,
      "administration": {
        "embeddedDataSpecifications": null,
        "version": "1",
        "revision": "0",
        "creator": null,
        "templateId": "https://admin-shell-io/idta-02018"
      },
      "idShort": "MaintenanceInstructions",
      "id": "https://mm-software.com/submodel/000-001/MaintenanceInstructions",
      "semanticId": {
        "type": "ModelReference",
        "referredSemanticId": null,
        "keys": [
          {
            "type": "Submodel",
            "value": "https://admin-shell.io/idta/SubmodelTemplate/MaintenanceInstructions/1/0"
          }
        ]
      },
      "supplementalSemanticId": null,
      "endpoints": [
        {
          "interface": "SUBMODEL-3.0",
          "protocolInformation": {
            "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9NYWludGVuYW5jZUluc3RydWN0aW9ucw",
            "endpointProtocol": "http",
            "endpointProtocolVersion": null,
            "subprotocol": null,
            "subprotocolBody": null,
            "subprotocolBodyEncoding": null,
            "securityAttributes": null
          }
        }
      ]
    }
  ]
}
```

</details>

---

### Get Submodel Descriptor by AAS ID

> **Implementation Note**
> After validating that the submodel belongs to the requested shell, this endpoint delegates to the same Submodel Registry logic as `GET /submodel-descriptors/{submodelIdentifier}`.

Returns a specific Submodel Descriptor for a specific Asset Administration Shell.

- **Method:** `GET`
- **Route:** `/shell-descriptors/{aasIdentifier}/submodel-descriptors/{submodelIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – The Asset Administration Shell's unique id (UTF8-BASE64-URL-encoded)
  - `submodelIdentifier` *(string, required)* – The Submodel's unique id (UTF8-BASE64-URL-encoded)
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a single **SubmodelDescriptor**.
  - `400 Bad Request` – The provided `aasIdentifier` or `submodelIdentifier` is invalid.
  - `404 Not Found` – No matching submodel descriptor found for the given shell and submodel.
  - `500 Internal Server Error` – Unexpected server error.

### Flow Diagram - Get Submodel Descriptor by AAS ID

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant AasRepo as AAS Repository (superpath)
    participant SubReg as Submodel Registry

    Client->>DE: GET /shell-descriptors/{aasIdentifier}/submodel-descriptors/{submodelIdentifier}
    DE->>DE: Decode aasIdentifier and submodelIdentifier
    DE->>AasRepo: Validate submodel belongs to shell

    alt Submodel not referenced by shell
        DE-->>Client: 404 Not Found
    else Submodel is valid for shell
        DE->>SubReg: GET /submodel-descriptors/{submodelIdentifier}
        SubReg-->>DE: SubmodelDescriptor
        DE-->>Client: 200 OK – SubmodelDescriptor
    end
```

### Sample Response

> **Note**
> Example payloads for non-success responses (`400`, `404`, `500`, etc.) are available in the **Swagger UI** under the corresponding endpoint's **Responses** section.

<details>
<summary><strong>Expand sample response (200 OK)</strong></summary>

```json
{
  "description": [
    {
      "language": "en",
      "text": "The Submodel provides the means to access the Carbon Footprint of the asset."
    }
  ],
  "displayName": [
    {
      "language": "de",
      "text": "C02 Footprint"
    },
    {
      "language": "en",
      "text": "Carbon Footprint"
    }
  ],
  "extensions": null,
  "administration": {
    "embeddedDataSpecifications": null,
    "version": "1",
    "revision": "0",
    "creator": null,
    "templateId": "https://admin-shell.io/IDTA 02023-1-0"
  },
  "idShort": "CarbonFootprint",
  "id": "https://mm-software.com/submodel/000-001/CarbonFootprint",
  "semanticId": {
    "type": "ExternalReference",
    "referredSemanticId": null,
    "keys": [
      {
        "type": "GlobalReference",
        "value": "https://admin-shell.io/idta/CarbonFootprint/CarbonFootprint/1/0"
      }
    ]
  },
  "supplementalSemanticId": null,
  "endpoints": [
    {
      "interface": "SUBMODEL-3.0",
      "protocolInformation": {
        "href": "http://localhost:8080/submodels/aHR0cHM6Ly9tbS1zb2Z0d2FyZS5jb20vc3VibW9kZWwvMDAwLTAwMS9DYXJib25Gb290cHJpbnQ",
        "endpointProtocol": "http",
        "endpointProtocolVersion": null,
        "subprotocol": null,
        "subprotocolBody": null,
        "subprotocolBodyEncoding": null,
        "securityAttributes": null
      }
    }
  ]
}
```

</details>

---

### Downstream Endpoints Used

- **Plugin Service**
  - `GET /metadata/shells` – to fetch paginated shell metadata for the list request.
  - `GET /metadata/shells/{encodedAasIdentifier}` – to fetch shell metadata for a single shell by ID.
- **AAS Registry**
  - `GET /shell-descriptors/{encodedTemplateId}` – to fetch the ShellDescriptor template (provides `assetKind`, `endpoints/protocolInformation`, and `specificAssetIds` field structure) used in descriptor composition.
- **AAS Repository (superpath validation)**
  - `GET /shells/{aasIdentifier}/submodel-refs` – to resolve/validate submodel references for submodel descriptor endpoints.
- **Submodel Registry**
  - `GET /submodel-descriptors/{submodelIdentifier}` – to fetch submodel descriptor payloads.