# Prefix Category

A group of related [Prefixes](prefix.md), such as Common or Honorific.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the category, e.g. "Common".
- **Validation:**
    - length >= 1 and <= 30

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the category.
- **Validation:** none

## Validation

- All required fields must be present.

## Notes

### References

- [prefix-category.json](prefix-category.json): the standard prefix categories, each with a fixed ID, name and description.

### Implementation hints

- All languages: load the standard categories from [prefix-category.json](prefix-category.json) rather than hard-coding them.
- All languages: the IDs never change, so references to a category stay valid. Name is unique across the data set.
