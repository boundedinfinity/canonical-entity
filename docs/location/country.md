# Country

A country or territory, independent of any one coding standard. It links to the entry for it in each standard that has one, such as [ISO 3166-1](/docs/specifications/iso/iso-3166.md). Other standards, such as GENC, FIPS and FIFA country codes, can be added later as more fields.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name the country is usually known by, e.g. "Germany".
- **Validation:**
    - length >= 1 and <= 100

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** Other names the country is known by, e.g. "Deutschland" or "Federal Republic of Germany".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 100
    - each element unique (review: non-standard rule)

### ISO 3166-1

- **Type:** [ISO 3166-1](/docs/specifications/iso/iso-3166.md)
- **Required:** no
- **Description:** The country's entry in ISO 3166-1, if it has one.
- **Validation:** none

## Validation

- At least one field must be present (review: non-standard rule).

## Notes

### References

- [ISO 3166-1](/docs/specifications/iso/iso-3166.md)
