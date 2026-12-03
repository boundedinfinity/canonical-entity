# Mass

An amount of mass in a given [Mass Unit](mass-unit.md), e.g. `70.5 kg`.

## Fields

### Amount

- **Type:** float
- **Required:** yes
- **Description:** How much mass, in the given unit, e.g. `70.5`.
- **Validation:**
    - >= 0

### Unit

- **Type:** [Mass Unit](mass-unit.md)
- **Required:** yes
- **Description:** The unit the amount is measured in, e.g. kilogram.

## Validation

- All required fields must be present.

## Representation

- **Format:** the amount, one space, then the unit's symbol, e.g. `70.5 kg`
- **Validation:**
    - matches `^[0-9]+(\.[0-9]+)? (mg|cg|dg|g|dag|hg|kg|t|gr|dr|oz|lb|tn|dwt|oz t|lb t|s ap|dr ap|oz ap|lb ap)$`

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Mass](mass.md)
- **Description:** Reads the written form, e.g. `70.5 kg`, into a Mass. Fails if the string doesn't match the format.

### Convert

- **Inputs:** [Mass Unit](mass-unit.md)
- **Outputs:** [Mass](mass.md)
- **Description:** Returns the same mass in the given unit, using each unit's size in kilograms (the SI Value of its linked standard entry).

## Notes

### References

- [Mass Unit](mass-unit.md)
- [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md)
- [UCUM](/docs/specifications/ucum/ucum.md)
- NIST SI Guide (SP 811), Appendix B, conversion factors: https://www.nist.gov/pml/special-publication-811

### Implementation hints

- All languages: Parse may trim surrounding whitespace before matching.
- All languages: the symbols are each unit's first abbreviation in [NIST Handbook 44](/docs/specifications/nist/nist-handbook-44.md), leaving out `cwt`, which two units share. Units without one can't be written in this form.
