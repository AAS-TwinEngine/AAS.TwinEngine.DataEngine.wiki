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
- The template defines the collection structure and may already contain values.
- DataEngine evaluates each child in its structural context and builds a semantic branch only for content that still needs resolution.
- A non-empty collection with all children resolved in the template is omitted from plugin data requests and preserved in the response.
- Each child **SubmodelElement** inside the collection is treated as:
    - A leaf node (for example, an unresolved Property, File, or Blob), or
    - A branch node (for example, a partially resolved Range, multi-language property, nested collection, or list).

### Template value resolution
Template values and plugin values can coexist in a single collection. DataEngine requests only unresolved values and preserves the populated template content when filling the result.

| Template content | DataEngine behavior |
| --- | --- |
| Populated Property, including `0` or `false` | Keep the template value; do not request it. |
| Missing, empty, whitespace-only, or case-insensitive `null` string | Treat as unresolved and request the corresponding value. Surrounding whitespace is ignored when recognizing `null`. |
| Partially populated Range or multi-language property | Keep resolved endpoints/languages and request only the missing ones. |
| Single collection prototype with static and dynamic children | Request the dynamic children; retain the static template values in each plugin-generated instance. |
| Fully populated collection | Keep it without a plugin data request for that collection; no additional instances are discovered through that omitted request. |
| Empty collection | Preserve the empty structure. There are no child semantic IDs to request. |

For example, a contact prototype can contain `Company = "M&M Software"` while `Name` and `Department` are unresolved. Only `Name` and `Department` are requested. If the plugin supplies two contacts, both generated contacts keep the template company value.

These are DataEngine resolution rules, not additional AAS metamodel rules. They apply to individual submodel/element retrieval and batch retrieval. A mixed submodel can still call the plugin for its other unresolved elements.

### Multiple instances already in the template
Repeated sibling collections or lists with the same resolved semantic ID are validated at request time. Every mandatory value (`One` or `OneToMany`) must be populated in every template instance, including nested mandatory content. If one is unresolved, DataEngine throws `TemplateNotValidException`; it does not ask the plugin to repair that mandatory value.

Fully populated template instances are retained as distinct entries in their existing order. Identical semantic IDs in unrelated structural contexts are not treated as a single resolved value. DataEngine does not infer business-key correlation or deduplicate template and plugin entries.

### Handling multiple collection instances
When a collection prototype still needs plugin values, plugins may return multiple value sets for its **semanticId**. Each value set represents one logical instance of the collection.

For each returned instance, DataEngine:
- Duplicates the collection structure from the template
- Populates unresolved child elements using plugin-provided values and retains populated template values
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
DataEngine creates multiple collection instances based on the template and populates them with plugin values. The original empty prototype is shown above; the response below contains the actual returned identifiers.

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
            "value": "CERTX94B22"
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
            "value": "CERTX94B23"
            }
        ]
    }
]
```

## Constraints and behavior
- The template defines the authoritative structure of the collection.
- DataEngine retains the template-defined child types and relative positions; repeatable prototypes can expand into multiple instances at their original position.
- Plugins must return values that align with the collection's internal structure.
- If a requested value is not provided, its existing template content is retained; an unresolved value may remain unresolved. This does not bypass mandatory-value validation for repeated template instances.
- For a plugin-driven prototype, multiple returned value sets can create additional collection instances. A fully resolved template collection is not queried for additional plugin instances.
- Each additional instance receives a unique **idShort** via index suffixing.
- Indexed access relies on a stable ordering of collection instances.
