# Date Category

The kind of [Date](date.md) something is, such as a birth date, a death date or a wedding anniversary.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the category, e.g. "Birth".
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

- [date-category.json](date-category.json): the standard date categories, each with a fixed ID, name and description.

### Implementation hints

- All languages: load the standard categories from [date-category.json](date-category.json) rather than hard-coding them.
- All languages: the IDs never change, so references to a category stay valid. Name is unique across the data set.
