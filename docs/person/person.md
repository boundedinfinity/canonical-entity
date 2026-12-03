# Person

Information about a person: the [Names](categorized-name.md) they go by, and their [Email Addresses](/docs/address/email-address.md) and [Mailing Addresses](/docs/address/mailing-address.md).

## Identity

[ID](/docs/id/id.md)

## Fields

### Names

- **Type:** List [Categorized Name](categorized-name.md)
- **Required:** yes
- **Description:** The names the person goes by.
- **Validation:**
    - at least 1 element (review: non-standard rule)
    - each element unique (review: non-standard rule)

### Preferred Name

- **Type:** integer
- **Required:** no
- **Description:** The index in Names of the name the person prefers, counting from 0.
- **Validation:**
    - >= 0

### Sex

- **Type:** [Sex](sex.md)
- **Required:** no
- **Description:** The person's sex, as recorded on documents and in records.
- **Validation:** none

### Dates

- **Type:** List [Categorized Date](/docs/measurement/time/categorized-date.md)
- **Required:** no
- **Description:** Dates in the person's life, such as their birth date.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Height

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** How tall the person is, e.g. `1.75 m`.
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Weight

- **Type:** [Mass](/docs/measurement/mass/mass.md)
- **Required:** no
- **Description:** How much the person weighs, e.g. `70.5 kg`.
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Body Measurement

- **Type:** [Body Measurement](body-measurement.md)
- **Required:** no
- **Description:** The person's body measurements for fitting clothing, e.g. waist girth and inside leg length.
- **Validation:** none

### Languages

- **Type:** List [Language](/docs/language/language.md)
- **Required:** no
- **Description:** The languages the person speaks, e.g. English and German.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Preferred Language

- **Type:** integer
- **Required:** no
- **Description:** The index in Languages of the language the person prefers, counting from 0.
- **Validation:**
    - >= 0

### Email Addresses

- **Type:** List [Email Address](/docs/address/email-address.md)
- **Required:** no
- **Description:** Email addresses that reach the person.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Preferred Email Address

- **Type:** integer
- **Required:** no
- **Description:** The index in Email Addresses of the address the person prefers, counting from 0.
- **Validation:**
    - >= 0

### Mailing Addresses

- **Type:** List [Mailing Address](/docs/address/mailing-address.md)
- **Required:** no
- **Description:** Postal addresses for sending mail to the person.
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

### Preferred Mailing Address

- **Type:** integer
- **Required:** no
- **Description:** The index in Mailing Addresses of the address the person prefers, counting from 0.
- **Validation:**
    - >= 0

### Description

- **Type:** [Description](/docs/util/description.md)
- **Required:** no
- **Description:** The description of the person.
- **Validation:** none

### Labels

- **Type:** List [Label](/docs/label/label.md)
- **Required:** no
- **Description:** Labels that categorize the person, e.g. "Customer" or "Family".
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

## Validation

- All required fields must be present.
- Preferred Name, if present, must be less than the number of Names (review: non-standard rule).
- At most one element of Dates may have the Birth category, and at most one the Death category (review: non-standard rule).
- Preferred Language, if present, requires Languages and must be less than their number (review: non-standard rule).
- Preferred Email Address, if present, requires Email Addresses and must be less than their number (review: non-standard rule).
- Preferred Mailing Address, if present, requires Mailing Addresses and must be less than their number (review: non-standard rule).

## Notes

### Implementation hints

- All languages: if a Preferred field is missing, the first element of its list is preferred. Use the Name of the preferred Categorized Name when you need one name to show for the person.
- All languages: Height, Weight and Body Measurement hold the most recent known values; they aren't a history.
