# Area

An amount of area in a given [Area Unit](area-unit.md), e.g. `2.5 ha`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much area, in the given unit, e.g. `2.5`.
- **Validation:**
    - >= 0

### Unit

- **Type:** [Area Unit](area-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. hectare.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `2.5 ha`
- **Validation:**
    - matches `^[0-9]+(\.[0-9]+)? (mm²|cm²|dm²|m²|a|ha|km²|in²|ft²|yd²|rd²|ch²|ac|mi²)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Area](area.md)
- **Description:** Reads the written form, e.g. `2.5 ha`, into an Area. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Area Unit](area-unit.md)
- **Outputs:** [Area](area.md)
- **Description:** Returns the same area in the given unit, using each unit's size in square metres (the SI Value or SI Ratio of its linked standard entry).

## Notes

### References

- [Area Unit](area-unit.md)
- [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the symbols are each unit's first abbreviation in [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md); the are is `a` and the hectare `ha`, not `dam²` and `hm²`. Units without one, such as the survey units, can't be written in this form.
- All languages: when either unit has an SI Ratio (the U.S. survey units), convert with exact fractions, not floats.
- All languages: the square symbols use the superscript `²` (U+00B2); `m2` written with a plain 2 is invalid.
