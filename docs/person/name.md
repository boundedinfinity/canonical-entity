# Name

The name of a person, made of a given name, any middle names and a family name, with optional [Prefixes](prefix.md) such as Doctor (Dr.) and [Suffixes](suffix.md) such as Junior (Jr.).

## Identity

[ID](/docs/id/id.md)

## Fields

### Prefixes

- **Type:** List [Prefix](prefix.md)
- **Required:** no
- **Description:** Titles written before the name, in order, e.g. The Reverend, Doctor.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Given Name

- **Type:** string
- **Required:** no
- **Description:** The person's first or personal name, e.g. "Mary".
- **Validation:**
    - length >= 1 and <= 100

### Middle Names

- **Type:** List string
- **Required:** no
- **Description:** Names between the given name and the family name, in order, e.g. "Jane".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 100

### Family Name

- **Type:** string
- **Required:** no
- **Description:** The name shared with the person's family, e.g. "Smith" or "García Márquez".
- **Validation:**
    - length >= 1 and <= 100

### Suffixes

- **Type:** List [Suffix](suffix.md)
- **Required:** no
- **Description:** Designations written after the name, in order, e.g. Junior, Doctor of Philosophy.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Labels

- **Type:** List [Label](/docs/label/label.md)
- **Required:** no
- **Description:** Labels that categorize the name, e.g. "Legal" or "Maiden".
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

## Validation

- All required fields must be present.
- At least one of Given Name or Family Name must be present (review: non-standard rule).

## Notes

### References

- W3C, Personal names around the world: https://www.w3.org/International/questions/qa-personal-names

### Implementation hints

- All languages: the order of the parts when displayed depends on culture, e.g. many East Asian names put Family Name first. Store the parts separately and build the full name only for display.
- All languages: Given Name and Family Name can each hold several words, e.g. the Spanish family name "García Márquez". Don't split them on spaces.
