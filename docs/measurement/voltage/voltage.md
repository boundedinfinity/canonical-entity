# Voltage

The electric potential difference between two points, as an amount in a given [Voltage Unit](voltage-unit.md), e.g. `230 V` or `1.5 mV`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much voltage, in the given unit, e.g. `230`. It can be negative, since polarity matters.

### Unit

- **Type:** [Voltage Unit](voltage-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. volt.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `230 V`, `-1.5 mV`
- **Validation:**
    - matches `^-?[0-9]+(\.[0-9]+)? (nV|µV|mV|V|kV|MV)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Voltage](voltage.md)
- **Description:** Reads the written form, e.g. `230 V`, into a Voltage. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Voltage Unit](voltage-unit.md)
- **Outputs:** [Voltage](voltage.md)
- **Description:** Returns the same voltage in the given unit, using each unit's size in volts (the SI Value of its UCUM entry).

## Notes

### References

- [Voltage Unit](voltage-unit.md)
- [UCUM](/docs/specifications/ucum/ucum.md)

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the micro sign in `µV` is U+00B5, as in [Length](/docs/measurement/length/length.md) and [Angle](/docs/measurement/angle/angle.md).
- All languages: the amount is a single value. Whether it's DC, AC RMS or AC peak is up to the field that uses Voltage, e.g. "Mains Voltage (RMS)".
