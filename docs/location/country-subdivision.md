# Country Subdivision

A principal subdivision of a [Country](country.md), such as a state, province or region, independent of any one coding standard. It links to the entry for it in each standard that has one, such as [ISO 3166-2](/docs/specifications/iso/iso-3166-2.md). Other standards can be added later as more fields.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The name the subdivision is usually known by, e.g. "Bavaria".
- **Validation:**
    - length >= 1 and <= 100

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** Other names the subdivision is known by, e.g. "Bayern" or "Free State of Bavaria".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 100
    - each element unique (review: non-standard rule)

### Subdivision Name

- **Type:** string
- **Required:** no
- **Description:** What this kind of subdivision is called, e.g. "State", "Province" or "Region". If it isn't set, the Category of the ISO 3166-2 entry is used.
- **Validation:**
    - length >= 1 and <= 50

### Country

- **Type:** [Country](country.md)
- **Required:** yes
- **Description:** The country the subdivision belongs to.
- **Validation:** none

### ISO 3166-2

- **Type:** [ISO 3166-2](/docs/specifications/iso/iso-3166-2.md)
- **Required:** no
- **Description:** The subdivision's entry in ISO 3166-2, if it has one.
- **Validation:** none

## Validation

- All required fields must be present.
- At least one of Name, Aliases or ISO 3166-2 must be present (review: non-standard rule).
- ISO 3166-2, if present, must have a Country equal to the ISO 3166-1 of this subdivision's Country (review: non-standard rule).

## Notes

### References

- [Country](country.md)
- [ISO 3166-2](/docs/specifications/iso/iso-3166-2.md)

### Implementation hints

- All languages: when Subdivision Name is missing, use the ISO 3166-2 Category, if there is one.
