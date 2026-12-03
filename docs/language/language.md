# Language

A human language, such as English or German, independent of any one coding standard. It links to the entry for it in each standard that has one, such as [ISO 639](/docs/specifications/iso/iso-639.md) and [HL7 Language](/docs/specifications/hl7/hl7-language.md).

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name the language is usually known by, e.g. "German".
- **Validation:**
    - length >= 1 and <= 100

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** Other names the language is known by, e.g. "Deutsch".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 100
    - each element unique (review: non-standard rule)

### ISO 639

- **Type:** [ISO 639](/docs/specifications/iso/iso-639.md)
- **Required:** no
- **Description:** The language's entry in ISO 639, if it has one.
- **Validation:** none

### HL7 Language

- **Type:** [HL7 Language](/docs/specifications/hl7/hl7-language.md)
- **Required:** no
- **Description:** The language's entry in the HL7 Languages value set, if it has one, e.g. code `de`.
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).

## Notes

### References

- [ISO 639](/docs/specifications/iso/iso-639.md)
- [HL7 Language](/docs/specifications/hl7/hl7-language.md)

### Implementation hints

- All languages: if Name isn't set, use the Name of ISO 639, then the Name of HL7 Language.
- All languages: a two-letter HL7 Language code is the ISO 639 Set 1 Code, and a three-letter one is the Set 2 Terminology Code. HL7's group codes, such as `sgn` (sign languages), have no ISO 639 entry.
