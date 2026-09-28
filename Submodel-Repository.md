### Purpose

The **Submodel Repository** API provides **read access** to **submodels and submodel elements**, following the AAS/IDTA patterns. It is the main entry point for
clients that want **values** for a specific submodel.

## Main Endpoints

The actual route attributes are defined in the controllers, but conceptually they follow the IDTA standard and look like:

### Get All Submodels

- **Method:** `GET`
- **Route:** `/submodels`
- **Query parameters:**

  | Parameter    | Type    | Required | Description                                                                                                                                                                                     |
  | ------------ | ------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `semanticId` | string  | No       | Filters results to submodels whose template matches the given semantic ID (UTF-8 BASE64-URL-encoded). If provided and no template is found for that semantic ID, a `404 Not Found` is returned. |
  | `idShort`    | string  | No       | Filters the shells queried from plugins to those whose `IdShort` matches this value.                                                                                                            |
  | `limit`      | integer | No       | Maximum number of submodels to include in the response. Used for paging.                                                                                                                        |
  | `cursor`     | string  | No       | Server-generated cursor retrieved from `paging_metadata` of a previous response. Used to fetch the next page.                                                                                   |
  | `level`      | string  | No       | Determines the structural depth of the returned content. Accepted values: `deep`, `core`.                                                                                                       |
  | `extent`     | string  | No       | Controls how blob values are serialized. Accepted values: `withBlobValue`, `withoutBlobValue`.                                                                                                  |

- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paged list of AAS **Submodels**, each fully populated with values.
  - `400 Bad Request` – Returned when `limit`, `cursor` or `semanticId` values are invalid.
  - `404 Not Found` – Returned when `semanticId` or `idShort` is provided but no matching template is configured.
  - `500 Internal Server Error` – Returned on unexpected processing failures.

#### Flow Diagram - Get All Submodels

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: GET /submodels<br/>[semanticId?, idShort?, limit?, cursor?, level?, extent?]
    DataEngine->>Plugin: Query shell descriptors (filtered by idShort if set)
    Plugin-->>DataEngine: ShellDescriptorMetaData[]

    alt semanticId provided
        DataEngine->>DataEngine: Resolve filteredTemplateId from template repository
        alt filteredTemplateId not found
            DataEngine-->>Client: 404 Not Found
        end
    end

    DataEngine->>DataEngine: Fetch submodel refs per shell, deduplicate IDs
    DataEngine->>DataEngine: Apply paging (limit / cursor) → pagedIds

    loop For each paged submodel ID
      DataEngine->>DataEngine: Fetch & filter submodel template from template repository
    end

    alt Single plugin with hasSubmodelBatch: true
      DataEngine->>DataEngine: Group submodel requests by compatible schema
      DataEngine->>Plugin: POST /data – batch request with SubmodelIds[] and Schema
      Plugin-->>DataEngine: SubmodelId[] with Result[]
      DataEngine->>DataEngine: Match batch results to submodels and fill templates
    else Batch capability unavailable
      loop For each submodel request
        DataEngine->>Plugin: POST /data/{submodelId} – request live values
        Plugin-->>DataEngine: JsonObject (live values)
        DataEngine->>DataEngine: Fill template with values → ISubmodel
      end
    end

    DataEngine-->>Client: 200 OK – paged list of Submodels
```

---

### Get Submodel

- **Method:** `GET`
- **Route:** `/submodels/{submodelIdentifier}`
- **Route parameters:**
  - `submodelIdentifier` _(string, required)_ – Base64-encoded submodel identifier.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a full AAS **Submodel** with all populated elements.
  - `400 Bad Request` – Returned when `limit` or `cursor` values are invalid.
  - `404 Not Found` – Returned when `submodelIdentifier` is provided but no matching template is configured.
  - `500 Internal Server Error` – Returned on unexpected processing failures.

#### Flow Diagram - Get Submodel By Id

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: GET /submodels/{submodelId}<br/>[level?, extent?]
    DataEngine->>DataEngine: Decode Base64 submodelId
    DataEngine->>DataEngine: Resolve templateId via regex mapping rules from config

    alt template not found
        DataEngine-->>Client: 404 Not Found
    end

    DataEngine->>Plugin: POST /data/{submodelId} – request live values
    Plugin-->>DataEngine: JsonObject (live values)
    DataEngine->>DataEngine: Fill template with values, override SubmodelKind → Instance

    DataEngine-->>Client: 200 OK – Submodel JSON
```

---

### Get All SubmodelElements

- **Method:** `GET`
- **Route:** `/submodels/{submodelId}/submodel-elements`
- **Route parameters:**
  - `submodelIdentifier` _(string, required)_ – Base64-URL-encoded submodel identifier.
- **Query parameters:**

  | Parameter | Type    | Required | Description                                                                                                   |
  | --------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------- |
  | `limit`   | integer | No       | Maximum number of submodel elements to include in the response. Used for paging. Default: `100`.              |
  | `cursor`  | string  | No       | Server-generated cursor retrieved from `paging_metadata` of a previous response. Used to fetch the next page. |
  | `level`   | string  | No       | Determines the structural depth of the returned content. Accepted values: `deep`, `core`.                     |
  | `extent`  | string  | No       | Controls how blob values are serialized. Accepted values: `withBlobValue`, `withoutBlobValue`.                |

- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a paged list of all top-level **SubmodelElements** belonging to the specified submodel.
  - `400 Bad Request` – Returned when `limit` or `cursor` values are invalid.
  - `404 Not Found` – Returned when the submodel identified by `submodelId` does not exist or no template mapping is configured for it.
  - `500 Internal Server Error` – Returned on unexpected processing failures.

#### Flow Diagram - Get All Submodel Elements

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: GET /submodels/{submodelId}/submodel-elements<br/>[limit?, cursor?, level?, extent?]
    DataEngine->>DataEngine: Validate limit & cursor, decode Base64 submodelId
    DataEngine->>DataEngine: Resolve templateId via regex mapping rules from config

    alt template not found
        DataEngine-->>Client: 404 Not Found
    end

    DataEngine->>Plugin: POST /data/{submodelId} – request live values
    Plugin-->>DataEngine: JsonObject (live values)
    DataEngine->>DataEngine: Fill template with values → fully populated Submodel
    DataEngine->>DataEngine: Extract top-level SubmodelElements, apply paging (limit / cursor)

    DataEngine-->>Client: 200 OK – paged list of SubmodelElements
```

---

### Get SubmodelElement By IdShort

- **Method:** `GET`
- **Route:** `/submodels/{submodelId}/submodel-elements/{idShortPath}`
- **Route parameters:**
  - `submodelIdentifier` _(string, required)_ – Base64-encoded submodel identifier.
  - `idShortPath` _(string, required)_ – idShort-based path of the target SubmodelElement.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a single AAS **SubmodelElement** (e.g. Property, Range, Collection) identified by `idShortPath`.

Visit this page to see the supported submodel elements and response. - [Handling SubmodelElements](#Handling-SubmodelElements)

#### Flow Diagram - Get SubmodelElement By IdShort

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant DataEngine
    participant Plugin

    Client->>DataEngine: GET /submodels/{submodelId}/submodel-elements/{idShortPath}
    DataEngine->>DataEngine: Decode Base64 submodelId, URI-decode & validate idShortPath
    DataEngine->>DataEngine: Fetch reduced template scoped to idShortPath from template repository

    alt element not found at idShortPath
        DataEngine-->>Client: 404 Not Found
    end

    DataEngine->>Plugin: POST /data/{submodelId} – request live values (scoped schema)
    Plugin-->>DataEngine: JsonObject (live values for requested element)
    DataEngine->>DataEngine: Fill template with values, extract element at idShortPath

    DataEngine-->>Client: 200 OK – SubmodelElement JSON
```

---

### Get SubmodelElement Attachment By IdShort

- **Method:** `GET`
- **Route:** `/submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/attachment`
- **Route parameters:**
  - `submodelIdentifier` _(string, required)_ – Base64-URL-encoded identifier of the target submodel.
  - `idShortPath` _(string, required)_ – URI-encoded idShort path of the target attachment-bearing SubmodelElement.
- **Query parameters:** None
- **Request body:** None
- **Responses:**
  - `200 OK` – Streams the attachment/blob payload for the resolved **SubmodelElement** at `idShortPath`.
  - `400 Bad Request` – Returned when `submodelIdentifier` cannot be decoded or `idShortPath` is invalid.
  - `404 Not Found` – Returned when no template mapping exists for the submodel, or no element is found at `idShortPath`.
  - `500 Internal Server Error` – Returned on unexpected processing failures.

#### Flow Diagram - Get SubmodelElement Attachment By IdShort

```mermaid
sequenceDiagram
  autonumber
  participant Client
  participant DataEngine
  participant Plugin
  participant ExternalAttachment as External Attachment URL

  Client->>DataEngine: GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/attachment
  DataEngine->>DataEngine: Decode Base64Url submodelIdentifier
  DataEngine->>DataEngine: URI-decode and validate idShortPath
  DataEngine->>DataEngine: Resolve template mapping and locate element path in template repository

  alt template mapping or element path not found
    DataEngine-->>Client: 404 Not Found
  end

  DataEngine->>Plugin: POST /data/{submodelId} – request live values
  Plugin-->>DataEngine: JsonObject (live values, including attachment endpoint URL)
  DataEngine->>DataEngine: Populate template values and resolve attachment endpoint for idShortPath

  alt invalid identifier or path format
    DataEngine-->>Client: 400 Bad Request
  else unexpected processing error
    DataEngine-->>Client: 500 Internal Server Error
  end

  DataEngine->>ExternalAttachment: GET {attachmentEndpointUrl}
  ExternalAttachment-->>DataEngine: Binary attachment stream
  DataEngine-->>Client: 200 OK – Stream attachment/blob payload to client
```

---

### Downstream Endpoints Used

- **Plugin Service**
  - `POST /data/{submodelId}` – to fetch individual submodel data.
  - `POST /data` – to fetch multiple submodel results in one batch when the plugin manifest advertises `hasSubmodelBatch: true`.
- **External Attachment Service**
  - `GET {attachmentEndpointUrl}` – to retrieve the binary attachment stream using the URL returned by plugin metadata.
- **Template Repository**
  - `GET /submodels/{templateId}` – to fetch the submodel template.

### Template Requirements

DataEngine expects at least:

- A template **Submodel** with:
  - `idShort` = logical name (e.g. `Nameplate`, `Reliability`, `ContactInformation`).
  - `semanticId` = template semantic reference (IDTA template ID).
- For each submodel element:
  - A valid `semanticId` which the Plugin understands and can map to data fields.

> [!IMPORTANT]
> Template submodels stored in the Template Repository may have a different `SubmodelKind` (for example, `Template`).
>
> Before returning a submodel to the client, DataEngine always overrides the `SubmodelKind` to `Instance`. As a result, clients always receive an **instance submodel**, regardless of how the template is stored in the repository.
