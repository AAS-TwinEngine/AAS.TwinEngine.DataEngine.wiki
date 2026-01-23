## Overview
A **SubmodelElementCollection** is a **SubmodelElement** used to group multiple SubmodelElements into a single structured unit. It represents a composite structure where child elements are logically related and share a common semantic context.

According to the **IDTA AAS specification**, a SubmodelElementCollection defines a reusable structural template that can contain Properties, other collections, lists, or complex elements.

**DataEngine** supports SubmodelElementCollection as a structural building block and treats the template as the authoritative definition of the collection's internal structure.

## Semantics and intent
- A **SubmodelElementCollection** represents a logical grouping of SubmodelElements.
- The **semanticId** of the collection defines the meaning of the entire group, not the individual child elements.
- The internal structure (child elements, their types, and order) is fully defined by the template.
- Collections may be nested inside other collections.
- Because a collection represents structure rather than a single value, runtime population must preserve the template-defined hierarchy.

## How DataEngine handles SubmodelElementCollection
DataEngine applies the following handling rules for SubmodelElementCollection elements:
- The collection **semanticId** is extracted from the template during submodel or submodel element requests.
- The template defines one structural instance of the collection.
- DataEngine builds a semantic tree, treating the collection **semanticId** as a branch node.
- Each child **SubmodelElement** inside the collection is treated as:
  - A leaf node (Property, Range, File, Blob, etc.), or
  - A branch node (nested collections or lists)

### Handling multiple collection instances
Plugins may return multiple value sets for the same collection **semanticId**. Each value set represents one logical instance of the collection.

For each returned instance, DataEngine:
- Duplicates the collection structure from the template
- Populates child elements using plugin-provided values
- Appends an index to the collection **idShort** to ensure uniqueness (Example: `DocumentId` → `DocumentId0`, `DocumentId1`, `DocumentId2`, …)

This ensures that multiple instances of the same collection can coexist in the response without ambiguity.


### Indexed access for collection elements
When a client requests a specific collection instance, DataEngine applies an index-based addressing mechanism.

The request **semanticId** is expanded using: `<CollectionSemanticId><SubmodelElementIndexContextPrefix><Index>`

- The index corresponds to the position of the collection instance.
- The index context prefix is configurable.
- This allows precise targeting of a single collection instance.
## Example

### Submodel template (from Template Repository)
The template defines a single collection structure.

```json
{
    "idShort": "DocumentId",
    "modelType": "SubmodelElementCollection",
    "semanticId": {
    "type": "ExternalReference",
    "keys": [
        {
            "type": "GlobalReference",
        "value": "0173-1#02-ABI501#003"
        }
        ]
    },
    "value": [
        {
            "modelType": "Property",
            "idShort": "DocumentIdentifier",
            "semanticId": {
            "type": "ExternalReference",
            "keys": [
                { "type": "GlobalReference", "value": "0173-1#02-AAO099#004" }
            ]
        },
        "valueType": "xs:string",
        "value": ""
        }
    ]
}
```
### Value provided by Plugin
The Plugin returns multiple value sets for the collection **semanticId**.

```json
{
    "0173-1#02-ABI501#003": [
    {
        "0173-1#02-AAO099#004": "CERTX94B22"
    },
    {
        "0173-1#02-AAO099#004": "CERTX94B23"
    }
    ]
}
```

### DataEngine response to user
DataEngine creates multiple collection instances based on the template and populates them with plugin values.

```json
[
    {
        "idShort": "DocumentId0",
        "modelType": "SubmodelElementCollection",
        "semanticId": {
        "type": "ExternalReference",
        "keys": [
            {
                "type": "GlobalReference",
            "value": "0173-1#02-ABI501#003"
            }
            ]
        },
        "value": [
            {
                "modelType": "Property",
                "idShort": "DocumentIdentifier",
                "semanticId": {
                "type": "ExternalReference",
                "keys": [
                    { "type": "GlobalReference", "value": "0173-1#02-AAO099#004" }
                ]
            },
            "valueType": "xs:string",
            "value": ""
            }
        ]
    },
    {
        "idShort": "DocumentId1",
        "modelType": "SubmodelElementCollection",
        "semanticId": {
        "type": "ExternalReference",
        "keys": [
            {
                "type": "GlobalReference",
            "value": "0173-1#02-ABI501#003"
            }
            ]
        },
        "value": [
            {
                "modelType": "Property",
                "idShort": "DocumentIdentifier",
                "semanticId": {
                "type": "ExternalReference",
                "keys": [
                    { "type": "GlobalReference", "value": "0173-1#02-AAO099#004" }
                ]
            },
            "valueType": "xs:string",
            "value": ""
            }
        ]
    }
]
```

## Constraints and behavior
- The template defines the authoritative structure of the collection.
- DataEngine does not add, remove, or reorder child elements.
- Plugins must return values that align with the collection's internal structure.
- If fewer values are returned than template elements, remaining values stay empty.
- If more values are returned, additional collection instances are created.
- Each additional instance receives a unique **idShort** via index suffixing.
- Indexed access relies on a stable ordering of collection instances.
