# Sex

A person's sex, as recorded on documents and in records, independent of any one coding standard. It links to the entry for it in each standard that has one, such as [HL7 Administrative Gender](/docs/specifications/hl7/hl7-administrative-gender.md) and [ISO/IEC 5218](/docs/specifications/iso/iso-iec-5218.md). It is separate from gender, which would be its own entity.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name of the sex, e.g. "Female". If set, it's used instead of the name from the linked standards.
- **Validation:**
    - length >= 1 and <= 50

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the sex means, e.g. "Neither male nor female." If set, it's used instead of the description from the linked standards.
- **Validation:** none

### ISO/IEC 5218

- **Type:** [ISO/IEC 5218](/docs/specifications/iso/iso-iec-5218.md)
- **Required:** no
- **Description:** The sex's entry in ISO/IEC 5218, if it has one, e.g. code `2`.
- **Validation:** none

### HL7 Administrative Gender

- **Type:** [HL7 Administrative Gender](/docs/specifications/hl7/hl7-administrative-gender.md)
- **Required:** no
- **Description:** The sex's entry in HL7 Administrative Gender, if it has one, e.g. code `female`.
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).

## Notes

### References

- [HL7 Administrative Gender](/docs/specifications/hl7/hl7-administrative-gender.md)
- [ISO/IEC 5218](/docs/specifications/iso/iso-iec-5218.md)
- [sex.json](sex.json): the usual sexes, with their names, descriptions and codes in each standard.

### Implementation hints

- All languages: if Name isn't set, use the Name of HL7 Administrative Gender, then the Name of ISO/IEC 5218. Do the same for Description.
- All languages: Other has no ISO/IEC 5218 code.
