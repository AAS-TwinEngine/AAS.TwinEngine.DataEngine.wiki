### Purpose

The **Submodel Registry** API allows clients to **discover which submodels exist**, their IDs, and semantics. It does **not** return submodel values, only
**descriptors**.

### Main Endpoint

#### Get SubmodelDescriptor by ID

- **Method:** `GET`
- **Route:** `/submodel-descriptors/{submodelIdentifier}`
- **Route parameters:**
    - `submodelIdentifier` *(string, required)* – Identifier of the target submodel descriptor.
- **Request body:** None
- **Responses:**
    - `200 OK` – Returns a single **SubmodelDescriptor`.

A typical example of **SubmodelDescriptor** includes:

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
- Information about endpoints where the actual submodel can be fetched.

### Specifications

- Follows the **AAS 3.1 / IDTA** standard for **SubmodelDescriptor** objects.
- Includes necessary metadata for client tools (like AAS Viewer) to
  know **where** and **how** to retrieve submodels.

### Template Registry Endpoints Required

DataEngine itself may rely on a **template-oriented registry** (BaSyx) for template descriptors, using endpoints such as:

- `GET /shell-descriptors` – for template shells.
- `GET /submodel-descriptors` – for template submodels.

These are configured via the `AasTemplateRegistry` and `SubmodelTemplateRegistry` settings and are used internally to
know which templates exist and how to resolve them by ID / semantic.

---