# HL7 Administrative Gender

A code from the HL7 FHIR AdministrativeGender value set, the gender a person or animal is recorded with for administrative purposes.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** string
- **Required:** yes
- **Description:** The HL7 code, e.g. `female`.
- **Validation:**
    - one of: male, female, other, unknown

### Name

- **Type:** string
- **Required:** yes
- **Description:** The English name of the code, e.g. "Female".
- **Validation:**
    - length >= 1 and <= 50

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the code means, e.g. "Neither male nor female."
- **Validation:** none

## Validation

- All required fields must be present.
- Name must equal the `name` of the entry with this Code in [hl7-administrative-gender.json](hl7-administrative-gender.json) (review: non-standard rule).

## Notes

### References

- HL7 FHIR R5 AdministrativeGender value set: https://hl7.org/fhir/valueset-administrative-gender.html
- [hl7-administrative-gender.json](hl7-administrative-gender.json): the codes, names and descriptions.
