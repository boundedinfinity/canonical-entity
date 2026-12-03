# Electric Current

The rate of flow of electric charge, as an amount in a given [Electric Current Unit](electric-current-unit.md), e.g. `16 A` or `250 mA`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much current, in the given unit, e.g. `16`. It can be negative, since direction matters.

### Unit

- **Type:** [Electric Current Unit](electric-current-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. ampere.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `16 A`, `-250 mA`
- **Validation:**
    - matches `^-?[0-9]+(\.[0-9]+)? (nA|µA|mA|A|kA)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Electric Current](electric-current.md)
- **Description:** Reads the written form, e.g. `16 A`, into an Electric Current. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Electric Current Unit](electric-current-unit.md)
- **Outputs:** [Electric Current](electric-current.md)
- **Description:** Returns the same current in the given unit, using each unit's size in amperes (the SI Value of its UCUM entry).

## Notes

### References

- [Electric Current Unit](electric-current-unit.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the micro sign in `µA` is U+00B5, as in [Length](/docs/measurement/length/length.md) and [Voltage](/docs/measurement/voltage/voltage.md).
- All languages: the amount is a single value. Whether it's DC, AC RMS or AC peak is up to the field that uses Electric Current, e.g. "Rated Current (RMS)".
