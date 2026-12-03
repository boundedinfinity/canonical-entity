# Suffix

A designation written after a person's name, such as Junior (Jr.) or Bachelor of Science (BS), to tell apart family members with the same name or show a degree they hold.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The full name of the suffix, e.g. "Junior".
- **Validation:**
    - length >= 1 and <= 50

### Abbreviations

- **Type:** List string
- **Required:** no
- **Description:** Short forms of the name. The first element is the primary abbreviation, e.g. "Jr.".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 10
    - each element unique (review: non-standard rule)

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the suffix.
- **Validation:** none

### Category

- **Type:** [Suffix Category](suffix-category.md)
- **Required:** yes
- **Description:** The category the suffix belongs to, e.g. Generational.
- **Validation:** none

## Validation

- All required fields must be present.

## Notes

### References

- [suffix.json](suffix.json): the standard suffixes, each with a fixed ID, name, abbreviations, description, and the ID of its category from [suffix-category.json](suffix-category.json).
- Master of Business Administration: https://en.wikipedia.org/wiki/Master_of_Business_Administration
- Master of Economics: https://en.wikipedia.org/wiki/Master_of_Economics

### Implementation hints

- All languages: load the standard suffixes from [suffix.json](suffix.json) rather than hard-coding them.
- All languages: the IDs in [suffix.json](suffix.json) never change, so references to a suffix stay valid.
- All languages: Name is unique across the data set. Abbreviations may repeat across different suffixes, e.g. "MS" for both Master of Science and Master of Economics.
