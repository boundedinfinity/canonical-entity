# ISO/IEC 5218

A code for a person's sex from the ISO/IEC 5218 standard, used in records and data exchange.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** string
- **Required:** yes
- **Description:** The ISO/IEC 5218 code, e.g. `2`.
- **Validation:**
    - one of: 0, 1, 2, 9

### Name

- **Type:** string
- **Required:** yes
- **Description:** The English name of the code, e.g. "Female" or "Not Applicable".
- **Validation:**
    - length >= 1 and <= 50

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the code means, e.g. "The sex isn't known."
- **Validation:** none

## Validation

- All required fields must be present.
- Name must equal the `name` of the entry with this Code in [iso-iec-5218.json](iso-iec-5218.json) (review: non-standard rule).

## Notes

### References

- ISO/IEC 5218:2022, Representation of human sexes: https://www.iso.org/standard/81682.html
- [iso-iec-5218.json](iso-iec-5218.json): the codes, names and descriptions.
