# Length

An amount of length in a given [Length Unit](length-unit.md), e.g. `1.8 m`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much length, in the given unit, e.g. `1.8`.
- **Validation:**
    - >= 0

### Unit

- **Type:** [Length Unit](length-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. metre.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `1.8 m`
- **Validation:**
    - matches `^[0-9]+(\.[0-9]+)? (nm|µm|mm|cm|dm|m|dam|hm|km|in|ft|yd|rd|fur|mi|li|ch)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Length](length.md)
- **Description:** Reads the written form, e.g. `1.8 m`, into a Length. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Length Unit](length-unit.md)
- **Outputs:** [Length](length.md)
- **Description:** Returns the same length in the given unit, using each unit's size in metres (the SI Value or SI Ratio of its linked standard entry).

## Notes

### References

- [Length Unit](length-unit.md)
- [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the symbols are each unit's first abbreviation in [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md). Units without one can't be written in this form.
- All languages: when either unit has an SI Ratio (the U.S. survey units), convert with exact fractions, not floats, so international and survey units don't drift.
