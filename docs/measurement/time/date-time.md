# Date Time

An exact moment, as a date and a time of day with its offset from UTC, written as in RFC 3339, e.g. `2026-12-02T14:30:00Z`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** RFC 3339 `date-time`: a [Date](date.md), then `T`, `t` or a space, then a [Time](time.md), e.g. `2026-12-02T14:30:00Z` or `2026-12-02 14:30:00.5-05:00`
- **Validation:**
    - matches `^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])[Tt ]([01][0-9]|2[0-3]):[0-5][0-9]:([0-5][0-9]|60)(\.[0-9]{1,9})?(Z|z|[+-]([01][0-9]|2[0-3]):[0-5][0-9])$`
    - the day must exist in the given month and year (review: non-standard rule)

The offset `-00:00` means the moment is known in UTC but the local offset is unknown.

## Examples

- Valid: `2026-12-02T14:30:00Z`
- Valid: `2026-12-02 14:30:00.5-05:00`
- Valid: `2026-12-02t14:30:00z`
- Invalid: `2026-12-02T14:30Z` (no seconds)
- Invalid: `2026-12-02T14:30:00` (no offset)
- Invalid: `2026-02-30T14:30:00Z` (the day doesn't exist)

## Operations

### Now

- **Inputs:** none
- **Outputs:** [Date Time](date-time.md)
- **Description:** Returns the current moment in UTC, e.g. `2026-12-02T14:30:00Z`.

### Date

- **Inputs:** none
- **Outputs:** [Date](date.md)
- **Description:** Returns the calendar day as written, in the value's own offset, e.g. `2026-12-02T23:30:00-05:00` → `2026-12-02`.

### Add

- **Inputs:** [Duration](duration.md)
- **Outputs:** [Date Time](date-time.md)
- **Description:** Returns the moment the duration after this one, keeping this value's offset. Years and months are added on the calendar first, then weeks and days, then hours, minutes and seconds. If the day doesn't exist in the resulting month, the month's last day is used, e.g. `2026-01-31T00:00:00Z` plus `P1M` → `2026-02-28T00:00:00Z` (review: non-standard rule).

## Notes

### References

- RFC 3339, Date and Time on the Internet: Timestamps, section 5.6: https://www.rfc-editor.org/rfc/rfc3339#section-5.6

### Implementation hints

- All languages: write values with an uppercase `T` and `Z`. Compare Date Times as moments, not as text, so `2026-12-02T14:30:00Z` equals `2026-12-02t14:30:00z` and `2026-12-02T09:30:00-05:00`.
- All languages: second `60` is a leap second, which only happens at 23:59:60 UTC on days with a published leap second. Most libraries can't represent it, so they read it as 59 or reject it.
- Go: `time.Parse(time.RFC3339Nano, s)` reads the uppercase `T` form. Replace `t` or a space with `T`, and `z` with `Z`, before parsing.
