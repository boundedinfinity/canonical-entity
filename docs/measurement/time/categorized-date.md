# Categorized Date

A [Date](date.md) together with its [Date Category](date-category.md), such as `1990-07-14` as a Birth date.

## Identity

[ID](/docs/id/id.md)

## Fields

### Date

- **Type:** [Date](date.md)
- **Required:** yes
- **Description:** The date itself.
- **Validation:** none

### Category

- **Type:** [Date Category](date-category.md)
- **Required:** yes
- **Description:** What the date marks, e.g. Birth.
- **Validation:** none

## Validation

- All required fields must be present.

## Notes

### Implementation hints

- All languages: a person can have several Categorized Dates, including more than one in the same category, such as two marriages.
