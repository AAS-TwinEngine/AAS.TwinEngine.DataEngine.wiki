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
                         "assetKind": 0,
                         "assetType": 0,
                         "endpoints": [
                           {
                             "interface": "AAS-3.0",
                             "protocolInformation": {
                               "href": "https://localhost:5059/shells/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvYWFzLzExNzBfMTE2MF8zMDUyXzY1Njg",
                               "endpointProtocol": "http",
                               "endpointProtocolVersion": null,
                               "subprotocol": null,
                               "subprotocolBody": null,
                               "subprotocolBodyEncoding": null,
                               "securityAttributes": null
                             }
                           }
                         ],
                         "globalAssetId": "https://example.com/ids/F/5350_5407_2522_6562",
                         "idShort": "SensorWeatherStationExample",
                         "id": "https://example.com/ids/aas/1170_1160_3052_6568",
                         "specificAssetIds": [],
                         "submodelDescriptors": null
                       },
                       {
                         "description": null,
                         "displayName": null,
                         "extensions": null,
                         "administration": null,
                         "assetKind": 0,
                         "assetType": 0,
                         "endpoints": [
                           {
                             "interface": "AAS-3.0",
                             "protocolInformation": {
                               "href": "https://localhost:5059/shells/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvYWFzLzIyMDYtMTYzMS8xMDAwLTg1OQ",
                               "endpointProtocol": "http",
                               "endpointProtocolVersion": null,
                               "subprotocol": null,
                               "subprotocolBody": null,
                               "subprotocolBodyEncoding": null,
                               "securityAttributes": null
                             }
                           }
                         ],
                         "globalAssetId": "https://example.com/ids/assets/2206-1631/1000-859",
                         "idShort": "2206-1631/1000-859",
                         "id": "https://example.com/ids/aas/2206-1631/1000-859",
                         "specificAssetIds": [],
                         "submodelDescriptors": null
                       }
                     ]
                   }
  ```
  
#### Get ShellDescriptor by ID

- **Method:** `GET`
- **Route:** `/shell-descriptors/{aasIdentifier}`
- **Route parameters:**
  - `aasIdentifier` *(string, required)* – Identifier of the target Asset Administration Shell.
- **Request body:** None
- **Responses:**
  - `200 OK` – Returns a single **ShellDescriptor**.

 ```json
 {
  "description": null,
  "displayName": null,
  "extensions": null,
  "administration": null,
  "assetKind": 0,
  "assetType": 0,
  "endpoints": [
    {
      "interface": "AAS-3.0",
      "protocolInformation": {
        "href": "https://localhost:5059/shells/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvYWFzLzExNzBfMTE2MF8zMDUyXzY1Njg",
        "endpointProtocol": "http",
        "endpointProtocolVersion": null,
        "subprotocol": null,
        "subprotocolBody": null,
        "subprotocolBodyEncoding": null,
        "securityAttributes": null
      }
    }
  ],
  "globalAssetId": "https://example.com/ids/F/5350_5407_2522_6562",
  "idShort": "SensorWeatherStationExample",
  "id": "https://example.com/ids/aas/1170_1160_3052_6568",
  "specificAssetIds": [],
  "submodelDescriptors": null
}
  ```

### Shell Descriptor Composition Requirements

For shell descriptor composition, DataEngine requires:
- Plugin metadata (`id`, `idShort`, `globalAssetId`, `specificAssetIds`) from `/shells-metadata`.
- A resolvable `shellTemplateId` based on configured `ShellTemplateMappings`.
- Shell details from AAS Repository (`GET /shells/{shellTemplateId}`), especially `assetInformation.assetKind`.
- DataEngine runtime configuration to construct descriptor `protocolInformation.href`.

### Shell Descriptor Creation Modes 

DataEngine supports two ways of creating and keeping Shell Descriptors up to date:

- **On Request**
  - When a client calls `GET /shell-descriptors` or `GET /shell-descriptors/{aasIdentifier}`,
    DataEngine asks the **Plugin** for shell metadata (`/shells-metadata`).
  - For each metadata item, DataEngine applies configured **ShellTemplateMappings** on the plugin `id`
    to resolve `shellTemplateId`.
  - DataEngine calls **AAS Repository** (`GET /shells/{shellTemplateId}`) to fetch shell details
    (for example `assetInformation.assetKind`).
  - DataEngine composes the shell descriptor from Plugin metadata + AAS Repository fields and builds
    `protocolInformation` (including `href`) in DataEngine,
    and returns the computed descriptor(s) directly to the caller.

- **Precomputed**
  - A background scheduler in DataEngine runs on a configured **cron** schedule.
  - It calls the Plugin (`GET /shells-metadata`).
  - For each metadata item, it resolves `shellTemplateId` using **ShellTemplateMappings**,
    calls **AAS Repository** (`GET /shells/{shellTemplateId}`), composes the descriptor,
    and then synchronizes it with the **AAS Registry** via
    `POST /shell-descriptors`, `PUT /shell-descriptors/{aasIdentifier}` and
    `DELETE /shell-descriptors/{aasIdentifier}`.
  - This keeps the external AAS Registry in sync with the Plugin data without user interaction.

### Downstream Endpoints Used

- **AAS Repository**
  - `GET /shells/{shellTemplateId}` – to fetch shell fields (for example `assetKind`) used in descriptor composition.

- **AAS Registry**
  - `GET /shell-descriptors` – to read currently registered descriptors (precomputed sync).
  - `POST /shell-descriptors` – to create new descriptors (precomputed sync).
  - `PUT /shell-descriptors/{aasIdentifier}` – to update existing descriptors (precomputed sync).
  - `DELETE /shell-descriptors/{aasIdentifier}` – to remove stale descriptors (precomputed sync).

### Authentication Note

In secured environments, DataEngine must use configured authentication for outbound calls to:
- Plugin APIs
- AAS Repository APIs
- AAS Registry APIs

These endpoints and credentials are configured via `AasEnvironment` and authentication configuration options.

---
