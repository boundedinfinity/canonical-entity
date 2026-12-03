# Ethnicity

An ethnic group a person identifies with, such as Hispanic or Latino or Indian, independent of any one coding standard. It links to the entry for it in each standard that has one, such as [OMB SPD 15](/docs/specifications/omb/omb-spd-15.md), [CDC Race and Ethnicity](/docs/specifications/cdc/cdc-race-and-ethnicity.md) and [ONS Ethnic Group 2021](/docs/specifications/uk/ons-ethnic-group-2021.md).

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name of the ethnicity, e.g. "Mexican". If set, it's used instead of the name from the linked standards.
- **Validation:**
    - length >= 1 and <= 100

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** What the ethnicity covers. If set, it's used instead of the description from the linked standards.
- **Validation:** none

### OMB SPD 15

- **Type:** [OMB SPD 15](/docs/specifications/omb/omb-spd-15.md)
- **Required:** no
- **Description:** The ethnicity's minimum category in OMB SPD 15, if it has one, e.g. Hispanic or Latino.
- **Validation:** none

### CDC Race and Ethnicity

- **Type:** [CDC Race and Ethnicity](/docs/specifications/cdc/cdc-race-and-ethnicity.md)
- **Required:** no
- **Description:** The ethnicity's entry in the CDC Race and Ethnicity code set, if it has one, e.g. code `2148-5` (Mexican).
- **Validation:** none

### ONS Ethnic Group 2021

- **Type:** [ONS Ethnic Group 2021](/docs/specifications/uk/ons-ethnic-group-2021.md)
- **Required:** no
- **Description:** The ethnicity's entry in the ONS Census 2021 ethnic groups, if it has one, e.g. code `3` (Asian, Asian British or Asian Welsh: Indian).
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).

## Notes

### References

- [OMB SPD 15](/docs/specifications/omb/omb-spd-15.md)
- [CDC Race and Ethnicity](/docs/specifications/cdc/cdc-race-and-ethnicity.md)
- [ONS Ethnic Group 2021](/docs/specifications/uk/ons-ethnic-group-2021.md)

### Implementation hints

- All languages: ethnicity is self-identified. Record what the person says; never infer it from a name, photo, language or anything else.
- All languages: ethnicity is special-category data under UK and EU GDPR Article 9, and sensitive in most other places. Store it only with a lawful basis, and restrict who can read it.
- All languages: if Name isn't set, use the Name of ONS Ethnic Group 2021, then CDC Race and Ethnicity, then OMB SPD 15. Use the Definition of OMB SPD 15 when Description isn't set.
- All languages: the standards' categories don't map one-to-one, e.g. ONS "Indian" falls under OMB "Asian", which has no Indian category of its own. Link each Ethnicity only to entries that mean the same group.
