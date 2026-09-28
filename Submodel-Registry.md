### Purpose

The **Submodel Registry** API allows clients to **discover which submodels exist**, their IDs, and semantics. It does **not** return submodel values, only
**descriptors**.

## Main Endpoint

### Get All SubmodelDescriptors

- **Method:** `GET`
- **Route:** `/submodel-descriptors`
- **Query parameters:**
    - `limit` *(int, optional)* – Maximum number of descriptors returned per page.
    - `cursor` *(string, optional)* – Cursor for pagination continuation.
- **Request body:** None
- **Responses:**
    - `200 OK` – Returns a paginated list of **SubmodelDescriptor** objects.
    - `400 Bad Request` – Invalid `limit` or `cursor`.
    - `404 Not Found` – No descriptors can be resolved.
    - `500 Internal Server Error` – Unexpected server error.

#### Flow Diagram - Get All SubmodelDescriptors

```mermaid
sequenceDiagram
    actor Client as AAS Viewer / Client
    participant DE as Data Engine
    participant Plugin as Plugin Service
    participant Repo as AAS Template Repository
    participant SubmodelRegistry as Submodel Template Registry

    Client->>DE: GET /submodel-descriptors?limit=&cursor=
    DE->>Plugin: GET /metadata/shells (existing shell flow)
    Plugin-->>DE: shell metadata
    DE->>Repo: build shells from templates (existing shell logic)
    Repo-->>DE: shell objects with submodel references
    DE->>DE: extract submodel IDs from shell.submodels

    loop for each unique submodel ID
        DE->>SubmodelRegistry: GET /submodel-descriptors/{id}
        SubmodelRegistry-->>DE: SubmodelDescriptor
        DE->>DE: reuse by-id descriptor normalization
    end

    DE->>DE: apply pagination
    DE-->>Client: 200 OK with paging_metadata + result[]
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
          "text": "The Submodel defines contact metadata."
        }
      ],
      "administration": {
        "version": "1",
        "revision": "0",
        "templateId": "https://admin-shell.io/idta/SubmodelTemplate/ContactInformation/1/0"
      },
      "idShort": "ContactInformation",
      "id": "https://example.com/ids/submodel/contact-information",
      "semanticId": {
        "type": "ModelReference",
        "keys": [
          {
            "type": "Submodel",
            "value": "0173-1#01-AHF578#003"
          }
        ]
      },
      "endpoints": [
        {
          "protocolInformation": {
            "href": "http://localhost:8080/submodels/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvc3VibW9kZWwvY29udGFjdC1pbmZvcm1hdGlvbg",
            "endpointProtocol": "http"
          },
          "interface": "SUBMODEL-3.0"
        }
      ]
    }
  ]
}
```

</details>

---

### Get SubmodelDescriptor by ID

- **Method:** `GET`
- **Route:** `/submodel-descriptors/{submodelIdentifier}`
- **Route parameters:**
    - `submodelIdentifier` *(string, required)* – Identifier of the target submodel descriptor.
- **Request body:** None
- **Responses:**
    - `200 OK` – Returns a single **SubmodelDescriptor`.
    - `400 Bad Request` – Invalid or missing `submodelIdentifier`.
    - `404 Not Found` – No descriptor found for the given ID.
    - `500 Internal Server Error` – Unexpected processing failure.

#### Flow Diagram - Get SubmodelDescriptor by ID

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant SubmodelRegistry as Submodel Template Registry

    Client->>DataEngine: GET /submodel-descriptors/{submodelIdentifier}
    DataEngine->>DataEngine: Decode Base64 submodelIdentifier → submodelId
    DataEngine->>DataEngine: Resolve templateId via regex mapping rules from config

    alt templateId not found
        DataEngine-->>Client: 404 Not Found
    end

    DataEngine->>SubmodelRegistry: GET /submodel-descriptors/{encodedTemplateId}
    SubmodelRegistry-->>DataEngine: SubmodelDescriptor (template-based)

    alt descriptor not found
        DataEngine-->>Client: 404 Not Found
    end

    DataEngine->>DataEngine: Override descriptor.Id with actual submodelId
    DataEngine->>DataEngine: Set endpoint href → {DataEngineBaseUrl}/submodels/{encodedSubmodelId}

    DataEngine-->>Client: 200 OK – SubmodelDescriptor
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
      "text": "The Submodel defines a set meta data for the handover of documentation from the manufacturer to the operator for industrial equipment"
    }
  ],
  "administration": {
    "version": "2",
    "revision": "0",
    "templateId": "https://admin-shell.io/idta-02004-2-0"
  },
  "idShort": "HandoverDocumentation",
  "id": "https://admin-shell.io/idta/SubmodelTemplate/HandoverDocumentation/2/0",
  "semanticId": {
    "type": "ModelReference",
    "keys": [
      {
        "type": "Submodel",
        "value": "0173-1#01-AHF578#003"
      }
    ]
  },
  "supplementalSemanticIds": [
    {
      "type": "ExternalReference",
      "keys": [
        {
          "type": "GlobalReference",
          "value": "https://api.eclass-cdp.com/0173-1-01-AHF578-003"
        }
      ]
    }
  ],
  "endpoints": [
    {
      "protocolInformation": {
        "href": "http://localhost:8080/submodels/aHR0cHM6Ly9hZG1pbi1zaGVsbC5pby9pZHRhL1N1Ym1vZGVsVGVtcGxhdGUvSGFuZG92ZXJEb2N1bWVudGF0aW9uLzIvMA",
        "endpointProtocol": "http"
      },
      "interface": "SUBMODEL-3.1"
    }
  ]
}
```

</details>

---

### Downstream Endpoints Used

- **Plugin Service**
  - `GET /metadata/shells` – to fetch paginated shell metadata for the list request.
- **AAS Registry**
  - `GET /shell-descriptors` – for template shells.
  - `GET /submodel-descriptors` – for template submodels.
