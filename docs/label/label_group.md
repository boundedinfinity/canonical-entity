# Label Group

A user-defined, named group of [Labels](label.md), used to organize related labels together.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the label group.
- **Validation:**
    - length >= 1 and <= 20

### Acronyms

- **Type:** List string
- **Required:** no
- **Description:** Short forms of the label group's name. The first element is the primary acronym.
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 2 and <= 10
    - each element unique (review: non-standard rule)

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the label group.
- **Validation:** none

### Labels

- **Type:** List [Label](label.md)
- **Required:** no
- **Description:** The labels in this group, in no particular order. A label can belong to more than one label group.
- **Validation:**
    - if present, at least 1 element
    - each element unique by identity (review: non-standard rule)

## Validation

- All required fields must be present.
