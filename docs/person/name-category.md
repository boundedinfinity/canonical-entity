# Name Category

The kind of [Name](name.md) a person goes by, such as a legal name, a nickname, a pen name or a stage name.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the category, e.g. "Pen Name".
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

- [name-category.json](name-category.json): the standard name categories, each with a fixed ID, name and description.

### Implementation hints

- All languages: load the standard categories from [name-category.json](name-category.json) rather than hard-coding them.
- All languages: the IDs never change, so references to a category stay valid. Name is unique across the data set.
