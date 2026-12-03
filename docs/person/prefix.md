# Prefix

A title written before a person's name, such as Mister (Mr.) or Dame, to address or refer to them.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The full name of the prefix, e.g. "Mister".
- **Validation:**
    - length >= 1 and <= 50

### Abbreviations

- **Type:** List string
- **Required:** no
- **Description:** Short forms of the name. The first element is the primary abbreviation, e.g. "Mr.".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 10
    - each element unique (review: non-standard rule)

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the prefix.
- **Validation:** none

### Category

- **Type:** [Prefix Category](prefix-category.md)
- **Required:** yes
- **Description:** The category the prefix belongs to, e.g. Common.
- **Validation:** none

## Validation

- All required fields must be present.

## Notes

### References

- [prefix.json](prefix.json): the standard prefixes, each with a fixed ID, name, abbreviations, description, and the ID of its category from [prefix-category.json](prefix-category.json).

### Implementation hints

- All languages: load the standard prefixes from [prefix.json](prefix.json) rather than hard-coding them.
- All languages: the IDs in [prefix.json](prefix.json) never change, so references to a prefix stay valid.
- All languages: Name is unique across the data set. Abbreviations may repeat across different prefixes.
