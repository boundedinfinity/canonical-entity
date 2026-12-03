# Date

A calendar day, with no time of day or time zone, written as in RFC 3339, e.g. `1990-07-14`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** RFC 3339 `full-date`: a four-digit year, two-digit month and two-digit day, separated by hyphens, e.g. `1990-07-14`
- **Validation:**
    - matches `^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$`
    - the day must exist in the given month and year (review: non-standard rule)

## Examples

- Valid: `1990-07-14`
- Valid: `2024-02-29` (leap year)
- Invalid: `1990-7-14` (one-digit month)
- Invalid: `2026-02-30` (the day doesn't exist)
- Invalid: `14/07/1990` (wrong format)

## Operations

### Today

- **Inputs:** string, a UTC offset as in [Time](time.md), e.g. `Z` or `-05:00`
- **Outputs:** [Date](date.md)
- **Description:** Returns the current calendar day at the given offset from UTC.

## Notes

### References

- RFC 3339, Date and Time on the Internet: Timestamps, section 5.6: https://www.rfc-editor.org/rfc/rfc3339#section-5.6

### Implementation hints

- All languages: a year is a leap year if it's divisible by 4, except years divisible by 100 that aren't divisible by 400.
- All languages: Today depends on the offset; at the same moment it can be a different day in different places.
