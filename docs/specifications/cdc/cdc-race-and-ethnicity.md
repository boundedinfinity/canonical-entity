# CDC Race and Ethnicity

One ethnicity code from the CDC Race and Ethnicity code set, such as `2135-2` (Hispanic or Latino) or `2148-5` (Mexican), with its name and the broader code it falls under.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** string
- **Required:** yes
- **Description:** The CDC code, e.g. `2148-5`.
- **Validation:**
    - matches `^[0-9]{4}-[0-9]$`
    - one of the `code` values in [cdc-race-and-ethnicity.json](cdc-race-and-ethnicity.json) (review: non-standard rule)

### Name

- **Type:** string
- **Required:** yes
- **Description:** The code's name, e.g. "Mexican".
- **Validation:**
    - length >= 1 and <= 100

### Parent Code

- **Type:** string
- **Required:** no
- **Description:** The code of the broader group this one falls under, e.g. `2135-2` (Hispanic or Latino) for `2148-5` (Mexican). Absent for the two top-level codes, Hispanic or Latino and Not Hispanic or Latino.
- **Validation:**
    - matches `^[0-9]{4}-[0-9]$`

## Validation

- All required fields must be present.
- Name and Parent Code must equal the `name` and `parent` of the entry with this Code in [cdc-race-and-ethnicity.json](cdc-race-and-ethnicity.json) (review: non-standard rule).

## Notes

### References

- CDC Race and Ethnicity Code Set, OID 2.16.840.1.113883.6.238, U.S. Centers for Disease Control and Prevention: https://terminology.hl7.org/CodeSystem-CDCREC.html
- HL7 v3 Ethnicity code system, version 6.0.0, OID 2.16.840.1.113883.5.50, the source of the data file. It carries the same codes and names as the ethnicity branch of the CDC code set: https://terminology.hl7.org/CodeSystem-v3-Ethnicity.html
- [cdc-race-and-ethnicity.json](cdc-race-and-ethnicity.json): the 43 ethnicity codes, with each one's `code`, `name` and `parent` code where it has one, in the code system's order.

### Implementation hints

- All languages: load the entries from [cdc-race-and-ethnicity.json](cdc-race-and-ethnicity.json) rather than hard-coding them. The JSON file has no IDs; generate one for each entry when loading.
- All languages: only the ethnicity codes are included. The CDC code set's race codes (under `1000-9`) and its "Ethnicity" heading code (`2133-7`), which isn't meant to be recorded, are left out.
- All languages: codes are three levels deep: Hispanic or Latino → e.g. Central American → e.g. Guatemalan. Follow Parent Code to roll a detailed code up, e.g. to report against [OMB SPD 15](/docs/specifications/omb/omb-spd-15.md)'s Hispanic or Latino.
- All languages: names are kept as the source spells them, including "Castillian" and "Belearic Islander".
- All languages: HL7 notes that `2186-5` (Not Hispanic or Latino) is kept for completeness, though HL7 discourages "not otherwise coded" values.
