## Overview
A **SubmodelElementList** is a **SubmodelElement** used to represent a list of homogeneous SubmodelElements. A DataEngine template can contain one prototype for plugin-driven expansion or multiple populated entries retained from the template.

According to the IDTA AAS specification, a SubmodelElementList differs from a SubmodelElementCollection in that:
- All list entries are of the same element type (typeValueListElement)
- Entries are accessed by index, not by unique idShort

**DataEngine** supports SubmodelElementList as a repeatable structural construct and treats the template as the authoritative definition of the list element structure.

## Semantics and intent
- A **SubmodelElementList** represents a sequence of similar elements.
- The **semanticId** of the list defines the meaning of the entire list.
- Each list entry represents one logical instance of the same concept.
- For plugin-driven expansion, the internal structure is defined by a prototype element inside the list; populated template lists can already contain several entries.
- The order of elements may be relevant (`orderRelevant = true`).
- Direct list entries have no `idShort`; children inside a collection-valued entry can have their own `idShort` values.
- According to the **IDTA AAS specification**, a SubmodelElementList differs from a SubmodelElementCollection in that:
    - All list entries are of the same element type (`typeValueListElement`).
    - Entries are accessed by index, not by unique `idShort`.

## How DataEngine handles SubmodelElementList
DataEngine applies the following handling rules for SubmodelElementList elements:
- DataEngine evaluates the template list and its entries in their structural context.
- A non-empty list whose entries are fully resolved is preserved without a plugin data request for that list.
- For unresolved entries, DataEngine builds a semantic branch containing only the values still needed.
- For a plugin-driven prototype, returned entries are created by:
    - Cloning the prototype element from the template
    - Populating unresolved values from the plugin while retaining populated template values

### Template value resolution

| Template list content | DataEngine behavior |
| --- | --- |
| One populated Property item | Keep that one item without requesting its value. |
| Several populated Property items sharing an item semantic ID | Preserve every item and its template order; do not collapse them into one item or request replacement values. |
| One or several fully populated collection items | Keep their existing values, count, and order without querying the plugin for more entries. |
| One partially populated collection prototype | Request only its unresolved values; preserve template defaults in every generated instance. Plugin data determines the generated item count and order. |
| One fully unresolved prototype | Request its mapped values using the existing plugin flow. |
| Empty or absent `value` array | Preserve the empty structure; no child semantic IDs can be requested. |

Populated values include numeric zero and boolean `false`. Missing values, empty or whitespace-only strings, and case-insensitive `null` strings (after trimming) are unresolved. Ranges and multi-language properties are resolved per endpoint and language respectively.

The TestPlugin CustomSubmodel demonstrates these cases with `SingleTemplateLanguage` (`en`), `FiveTemplateLanguages` (`en`, `de`, `fr`, `es`, `it`), `SingleTemplateMarking` (`CE`), `MultipleTemplateMarkings` (`CE`, `UKCA`), and the plugin-expanded `Markings` prototype. These are example extensions, not standard HandoverDocumentation elements.

### Multiple entries already in the template
When repeated list entries share a resolved semantic ID, every mandatory value (`One` or `OneToMany`) must already be populated in each occurrence. This includes mandatory children of collection-valued entries. DataEngine validates this at request time and throws `TemplateNotValidException` if a mandatory value is unresolved; it does not use plugin data to complete that repeated mandatory content.

For example, five populated language items are retained. If one of those five mandatory items is empty, the template is rejected. A single empty prototype remains eligible for plugin resolution. This is a DataEngine runtime rule, not an AAS metamodel constraint.

The same resolution policy applies to individual submodel/element requests and batch retrieval. A fully populated list is omitted from the data request even if another element of the same submodel still needs plugin values. DataEngine does not infer matches or deduplicate items between multiple static entries and plugin results.

### Handling multiple list entries
- For a list prototype that still needs data, plugins may return multiple value sets for the list **semanticId**.
- Each value set represents one list entry.
- DataEngine:
    - Creates one list entry per value set
    - Preserves the order returned by the Plugin when `orderRelevant = true`
- Unlike SubmodelElementCollection:
    - DataEngine does not modify `idShort` for list entries
    - Entries are accessed using index-based addressing only

### Indexed access for list elements
List elements are accessed using index-based addressing, not by `idShort`.

The request **semanticId** is expanded using: `<ListSemanticId><SubmodelElementIndexContextPrefix><Index>`

- The index refers to the position of the element in the list.
- The index context prefix is configurable.
- This mechanism allows precise retrieval of a single list entry.

## Example

### Submodel template (from Template Repository)
The template defines a single prototype element for the list.

```json
{
    "idShort": "Markings",
    "modelType": "SubmodelElementList",
    "orderRelevant": true,
    "semanticId": {
        "type": "ExternalReference",
        "keys": [
            { "type": "GlobalReference", "value": "0112/2///61360_7#AAS006#001" }
        ]
    },
    "typeValueListElement": "SubmodelElementCollection",
    "value": [
        {
            "modelType": "SubmodelElementCollection",
            "semanticId": {
                "type": "ExternalReference",
                "keys": [
                    { "type": "GlobalReference", "value": "0112/2///61360_7#AAS009#001" }
                ]
            },
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
                    "semanticId": {
                        "type": "ExternalReference",
                        "keys": [
                            { "type": "GlobalReference", "value": "0112/2///61987#ABA231#009" }
                        ]
                    },
                    "valueType": "xs:string",
                    "value": ""
                }
            ]
        }
    ]
}
```

### Value provided by Plugin
The Plugin response follows the list and collection branch structure. The repeated collection value sets below produce two list entries.

```json
{
    "0112/2///61360_7#AAS006#001": [
        {
            "0112/2///61360_7#AAS009#001": [
                { "0112/2///61987#ABA231#009": "0173-1#07-DAA603#004" },
                { "0112/2///61987#ABA231#009": "0173-1#07-DAA603#006" }
            ]
        }
    ]
}
```

### DataEngine response to user
DataEngine creates multiple list entries by cloning the template element and populating values. Entries are accessed by index.

```json
{
    "idShort": "Markings",
    "modelType": "SubmodelElementList",
    "typeValueListElement": "SubmodelElementCollection",
    "value": [
        {
            "modelType": "SubmodelElementCollection",
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
                    "valueType": "xs:string",
                    "value": "0173-1#07-DAA603#004"
                }
            ]
        },
        {
            "modelType": "SubmodelElementCollection",
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
                    "valueType": "xs:string",
                    "value": "0173-1#07-DAA603#006"
                }
            ]
        }
    ]
}
```

## Constraints and behavior
- All list entries must conform to the same structure defined by the template.
- DataEngine does not change the `idShort` of list elements.
- Access to list elements is index-based only.
- The template remains fully authoritative:
    - No adding or removing child elements
    - No changing element types
- For a plugin-driven prototype, additional value sets can create additional list entries; populated template defaults are retained in each clone.
- Fully resolved template lists retain their existing entries without querying the plugin for additional values.
- Mandatory values in repeated template entries must be resolved before plugin requests are made.