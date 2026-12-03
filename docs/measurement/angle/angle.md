# Angle

The amount of turn between two lines or directions, as an amount in a given [Angle Unit](angle-unit.md), e.g. `45°` or `1.5 rad`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much turn, in the given unit, e.g. `45`. It can be negative, e.g. for a clockwise turn, and can be more than one full turn.

### Unit

- **Type:** [Angle Unit](angle-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. degree.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, then the unit's symbol: one space before `rad`, `mrad`, `µrad` and `gon`, and no space before `°`, `′` and `″`, e.g. `45°`, `-1.5 rad`
- **Validation:**
    - matches `^-?[0-9]+(\.[0-9]+)?( (rad|mrad|µrad|gon)|°|′|″)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Angle](angle.md)
- **Description:** Reads the written form, e.g. `45°`, into an Angle. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Angle Unit](angle-unit.md)
- **Outputs:** [Angle](angle.md)
- **Description:** Returns the same angle in the given unit, using each unit's size in radians (the SI Value or SI Ratio of its UCUM entry, times π where Pi Multiple is true).

## Notes

### References

- [Angle Unit](angle-unit.md)
- [UCUM](/docs/specifications/ucum/ucum.md)
- The International System of Units (SI Brochure), 9th edition, BIPM, 2019, Table 8: https://www.bipm.org/en/publications/si-brochure

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the degree, minute and second symbols are `°` (U+00B0), `′` (U+2032) and `″` (U+2033), with no space before them, as the SI Brochure writes them. The ASCII `'` and `"` are invalid. The micro sign in `µrad` is U+00B5, as in [Length](/docs/measurement/length/length.md).
- All languages: between two units that both have Pi Multiple set, such as degrees and gons, convert with exact fractions: π cancels out. Converting to or from radians needs a floating-point π.
- All languages: Parse doesn't read compound values such as `12°34′56″`; split them and add the parts. The circle has no symbol and can't be written in this form.
