# Date Range

A span of calendar days from a start [Date](date.md) to an end Date, both included, e.g. `2026-01-01/2026-12-31`. Either end can be left open.

## Fields

### Start

- **Type:** [Date](date.md)
- **Required:** no
- **Description:** The first day of the range, included. Missing means the range has no start.
- **Validation:** none

### End

- **Type:** [Date](date.md)
- **Required:** no
- **Description:** The last day of the range, included. Missing means the range is ongoing, e.g. a job that hasn't ended.
- **Validation:** none

## Validation

- All required fields must be present.
- At least one of Start or End must be present (review: non-standard rule).
- If both are present, End must be on or after Start (review: non-standard rule).

## Representation

- **Format:** ISO 8601 time interval: the start, a slash, then the end, with `..` for an open end, e.g. `2026-01-01/2026-12-31`, `2026-01-01/..` or `../2026-12-31`
- **Validation:**
    - matches `^([0-9]{4}-[0-9]{2}-[0-9]{2}|\.\.)/([0-9]{4}-[0-9]{2}-[0-9]{2}|\.\.)$`
    - not both ends `..`, and each date and the order of the dates follow the field and cross-field rules (review: non-standard rule)

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Date Range](date-range.md)
- **Description:** Reads the written form, e.g. `2026-01-01/..`, into a Date Range. Fails if the string doesn't match the format.

### Contains

- **Inputs:** [Date](date.md)
- **Outputs:** bool
- **Description:** Returns whether the date falls within the range, ends included. An open end has no limit on that side.

### Overlaps

- **Inputs:** [Date Range](date-range.md)
- **Outputs:** bool
- **Description:** Returns whether the two ranges share at least one day.

### Days

- **Inputs:** none
- **Outputs:** integer
- **Description:** Returns the number of days in the range, ends included, e.g. `2026-01-01/2026-01-31` → 31. Fails if either end is open.

## Notes

### References

- ISO 8601-1:2019, Date and time, Part 1: Basic rules (time intervals): https://www.iso.org/standard/70907.html
- ISO 8601-2:2019, Date and time, Part 2: Extensions (open intervals with `..`): https://www.iso.org/standard/70908.html
- Library of Congress, Extended Date/Time Format (EDTF): https://www.loc.gov/standards/datetime/

### Implementation hints

- All languages: End is included. When a library expects an excluded end, pass End plus one day.
