# Suffix Category

A group of related [Suffixes](suffix.md), such as Generational or Academic Degree.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the category, e.g. "Generational".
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

- [suffix-category.json](suffix-category.json): the standard suffix categories, each with a fixed ID, name and description.

### Implementation hints

- All languages: load the standard categories from [suffix-category.json](suffix-category.json) rather than hard-coding them.
- All languages: the IDs never change, so references to a category stay valid. Name is unique across the data set.
