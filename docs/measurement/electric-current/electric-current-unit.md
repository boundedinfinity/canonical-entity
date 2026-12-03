# Electric Current Unit

A unit that electric current is measured in, such as the ampere or the milliampere, independent of any one standard. It links to the entry for it in each standard that defines it, such as [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md) and [UCUM](/docs/specifications/ucum/ucum.md).

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name of the unit, e.g. "Milliampere". If set, it's used instead of the name from the linked standards.
- **Validation:**
    - length >= 1 and <= 50

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the unit is, e.g. "One thousandth of an ampere." If set, it's used instead of the description from the linked standards.
- **Validation:** none

### IEEE 260.1

- **Type:** [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md)
- **Required:** no
- **Description:** The unit's entry in IEEE 260.1, if it has one, for its standard symbol, e.g. `A`.
- **Validation:** none

### UCUM

- **Type:** [UCUM](/docs/specifications/ucum/ucum.md)
- **Required:** no
- **Description:** The unit's entry in UCUM, if it has one, for its UCUM code and size, e.g. `mA`.
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).

## Notes

### References

- [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: if Name isn't set, use the Name of IEEE 260.1, then UCUM. Do the same for Description.
- All languages: take the symbol from IEEE 260.1, then the Print Symbol of UCUM. Take the size in amperes from UCUM.
- All languages: UCUM writes the ampere's name as "ampère". Set Name to "Ampere" to override it.
- All languages: NIST Handbook 44 and the UK Weights and Measures Act 1985 have no electrical units, so there are no fields for them.
