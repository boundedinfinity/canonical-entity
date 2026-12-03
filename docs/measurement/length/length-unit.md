# Length Unit

A unit that length is measured in, such as the metre or the foot, independent of any one standard. It links to the entry for it in each standard that defines it, such as [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md), [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md) and the [UK Weights and Measures Act 1985](/docs/specifications/uk/uk-weights-and-measures-act-1985.md).

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name of the unit, e.g. "Foot". If set, it's used instead of the name from the linked standards.
- **Validation:**
    - length >= 1 and <= 50

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the unit is, e.g. "The international foot, exactly 0.3048 metre." If set, it's used instead of the description from the linked standards.
- **Validation:** none

### IEEE 260.1

- **Type:** [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md)
- **Required:** no
- **Description:** The unit's entry in IEEE 260.1, if it has one, for its standard symbol, e.g. `ft`.
- **Validation:** none

### NIST Handbook 44

- **Type:** [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- **Required:** no
- **Description:** The unit's entry in NIST Handbook 44, Appendix C, if it has one, e.g. foot.
- **Validation:** none

### UK Weights and Measures Act 1985

- **Type:** [UK Weights and Measures Act 1985](/docs/specifications/uk/uk-weights-and-measures-act-1985.md)
- **Required:** no
- **Description:** The unit's entry in Schedule 1 of the UK Weights and Measures Act 1985, if it has one, e.g. foot.
- **Validation:** none

### UCUM

- **Type:** [UCUM](/docs/specifications/ucum/ucum.md)
- **Required:** no
- **Description:** The unit's entry in UCUM, if it has one, for its UCUM code, e.g. `[ft_i]`.
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).
- If two or more of NIST Handbook 44, UK Weights and Measures Act 1985 and UCUM are present, they must give the same size in metres, whether as SI Value or SI Ratio (review: non-standard rule).

## Notes

### References

- [IEEE 260.1](/docs/specifications/ieee/ieee-260-1.md)
- [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- [UK Weights and Measures Act 1985](/docs/specifications/uk/uk-weights-and-measures-act-1985.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: if Name isn't set, use the Name of NIST Handbook 44, then UK Weights and Measures Act 1985, then IEEE 260.1, then UCUM. Do the same for Description.
- All languages: take the symbol from IEEE 260.1, then NIST Handbook 44. Take the size in metres from NIST Handbook 44, then UK Weights and Measures Act 1985, then UCUM.
- All languages: the international foot (0.3048 m) and the U.S. survey foot (1200/3937 m) are different units, and so is every unit built on them (chain, mile and so on). They are different Length Units. Link each one only to the entries for that exact unit.
