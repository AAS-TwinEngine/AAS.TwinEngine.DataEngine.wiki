## Overview
A **SubmodelElementList** is a **SubmodelElement** used to represent an ordered list of homogeneous SubmodelElements. All elements in the list share the same structure and semantic meaning, defined by a single template element.

According to the IDTA AAS specification, a SubmodelElementList differs from a SubmodelElementCollection in that:
- All list entries are of the same element type (typeValueListElement)
- Entries are accessed by index, not by unique idShort

**DataEngine** supports SubmodelElementList as a repeatable structural construct and treats the template as the authoritative definition of the list element structure.

## Semantics and intent
- A **SubmodelElementList** represents a sequence of similar elements.
- The **semanticId** of the list defines the meaning of the entire list.
- Each list entry represents one logical instance of the same concept.
- The internal structure of each list entry is defined by a single template element inside the list.
- The order of elements may be relevant (`orderRelevant = true`).
- Unlike SubmodelElementCollection, list elements do not receive unique `idShort` values per instance.
- According to the **IDTA AAS specification**, a SubmodelElementList differs from a SubmodelElementCollection in that:
    - All list entries are of the same element type (`typeValueListElement`).
    - Entries are accessed by index, not by unique `idShort`.

## How DataEngine handles SubmodelElementList
DataEngine applies the following handling rules for SubmodelElementList elements:
- The list **semanticId** is extracted from the template during submodel or submodel element requests.
- The template defines one prototype element inside the list `value` array.
- DataEngine builds a semantic tree, treating the list **semanticId** as a branch node.
- Each returned list entry is created by:
    - Cloning the prototype element from the template
    - Populating it with plugin-provided values

### Handling multiple list entries
- Plugins may return multiple value sets for the list **semanticId**.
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
            "idShort": "Marking",
            "modelType": "SubmodelElementCollection",
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
                    "valueType": "xs:string",
                    "value": ""
                }
            ]
        }
    ]
}
```

### Value provided by Plugin
The Plugin returns multiple value sets, each representing one list entry.

```json
{
    "0112/2///61360_7#AAS006#001": [
        { "0112/2///61987#ABA231#009": "0173-1#07-DAA603#004" },
        { "0112/2///61987#ABA231#009": "0173-1#07-DAA603#006" }
    ]
}
```

### DataEngine response to user
DataEngine creates multiple list entries by cloning the template element and populating values. Entries are accessed by index.

```json
{
    "idShort": "Markings",
    "modelType": "SubmodelElementList",
    "value": [
        {
            "modelType": "SubmodelElementCollection",
            "idShort": "Marking",
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
                    "value": "0173-1#07-DAA603#004"
                }
            ]
        },
        {
            "modelType": "SubmodelElementCollection",
            "idShort": "Marking",
            "value": [
                {
                    "modelType": "Property",
                    "idShort": "MarkingName",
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
- If more values are returned, additional list entries are created.