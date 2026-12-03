# Volume

An amount of volume in a given [Volume Unit](volume-unit.md), e.g. `2.5 L`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much volume, in the given unit, e.g. `2.5`.
- **Validation:**
    - >= 0

### Unit

- **Type:** [Volume Unit](volume-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. litre.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `2.5 L`
- **Validation:**
    - matches `^[0-9]+(\.[0-9]+)? (mL|cL|dL|L|daL|hL|kL|mm³|cm³|dm³|m³|in³|ft³|yd³|cd|gi|gal|fl dr|fl oz|pk|bu)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Volume](volume.md)
- **Description:** Reads the written form, e.g. `2.5 L`, into a Volume. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Volume Unit](volume-unit.md)
- **Outputs:** [Volume](volume.md)
- **Description:** Returns the same volume in the given unit, using each unit's size in cubic metres (the SI Value or SI Ratio of its linked standard entry).

## Notes

### References

- [Volume Unit](volume-unit.md)
- [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the symbols are each unit's first abbreviation in [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md), leaving out `pt`, `qt` and `bbl`, which two units share. Units without one can't be written in this form.
- All languages: when either unit has an SI Ratio (the survey acre-foot, the imperial minim), convert with exact fractions, not floats.
- All languages: the cubic symbols use the superscript `³` (U+00B3); `cm3` written with a plain 3 is invalid.
