# OMB SPD 15

One of the seven minimum race and ethnicity categories in the US Office of Management and Budget's Statistical Policy Directive No. 15, as revised in 2024, with its definition.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The category's name, e.g. "Hispanic or Latino".
- **Validation:**
    - one of: American Indian or Alaska Native, Asian, Black or African American, Hispanic or Latino, Middle Eastern or North African, Native Hawaiian or Pacific Islander, White

### Definition

- **Type:** string
- **Required:** yes
- **Description:** The category's definition, as the directive writes it, e.g. "Includes individuals of Mexican, Puerto Rican, Salvadoran, Cuban, Dominican, Guatemalan, and other Central or South American or Spanish culture or origin."
- **Validation:**
    - length >= 1 and <= 500

## Validation

- All required fields must be present.
- Definition must equal the `definition` of the entry with this Name in [omb-spd-15.json](omb-spd-15.json) (review: non-standard rule).

## Notes

### References

- Revisions to OMB's Statistical Policy Directive No. 15: Standards for Maintaining, Collecting, and Presenting Federal Data on Race and Ethnicity, 89 FR 22182, 29 March 2024: https://www.govinfo.gov/content/pkg/FR-2024-03-29/html/2024-06469.htm
- Effective 28 March 2024 for new record keeping and reporting; existing collections must comply by 28 March 2029.
- [omb-spd-15.json](omb-spd-15.json): the seven categories, in the directive's order, with their `name` and `definition`.

### Implementation hints

- All languages: load the entries from [omb-spd-15.json](omb-spd-15.json) rather than hard-coding them. The JSON file has no IDs; generate one for each entry when loading.
- All languages: the directive uses one combined race and ethnicity question, and a person may select more than one category. A single selection is a complete answer.
- All languages: the directive also requires detailed categories within each minimum category, e.g. Mexican within Hispanic or Latino, unless an agency is exempted. Those aren't entries here; use [CDC Race and Ethnicity](/docs/specifications/cdc/cdc-race-and-ethnicity.md) for detailed Hispanic or Latino groups.
- All languages: the categories are socio-political constructs, not biological or genetic ones, as the directive says.
