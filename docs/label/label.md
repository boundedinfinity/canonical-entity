# Label

A user-defined label that can be attached to an entity to categorize it.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the label.
- **Validation:**
    - length >= 1 and <= 20

### Acronyms

- **Type:** List string
- **Required:** no
- **Description:** Short forms of the label's name. The first element is the primary acronym.
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 2 and <= 10
    - each element unique (review: non-standard rule)

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the label.
- **Validation:** none

## Validation

- All required fields must be present.
