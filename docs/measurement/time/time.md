# Time

A time of day with its offset from UTC, with no date, written as in RFC 3339, e.g. `14:30:00-05:00`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** RFC 3339 `full-time`: a [Partial Time](partial-time.md) followed by its offset from UTC, either `Z` (or `z`) for UTC or a sign, two-digit hours, a colon and two-digit minutes, e.g. `14:30:00-05:00` or `14:30:00Z`
- **Validation:**
    - matches `^([01][0-9]|2[0-3]):[0-5][0-9]:([0-5][0-9]|60)(\.[0-9]{1,9})?(Z|z|[+-]([01][0-9]|2[0-3]):[0-5][0-9])$`

The offset `-00:00` means the time is in UTC but the local offset is unknown.

## Examples

- Valid: `14:30:00-05:00`
- Valid: `14:30:00Z`
- Valid: `14:30:00z`
- Valid: `23:59:60Z` (leap second)
- Invalid: `14:30:00` (no offset)
- Invalid: `24:00:00Z` (hour out of range)
- Invalid: `14:30:00+0500` (no colon in the offset)

## Operations

### Partial Time

- **Inputs:** none
- **Outputs:** [Partial Time](partial-time.md)
- **Description:** Returns the time of day without its offset, e.g. `14:30:00-05:00` → `14:30:00`.

## Notes

### References

- RFC 3339, Date and Time on the Internet: Timestamps, sections 4.3 and 5.6: https://www.rfc-editor.org/rfc/rfc3339#section-5.6

### Implementation hints

- All languages: write values with an uppercase `Z`. Compare times as moments, not as text, so `14:30:00Z` equals `14:30:00z` and `09:30:00-05:00`.
- All languages: second `60` is a leap second, which only happens at 23:59:60 UTC on days with a published leap second. Most libraries can't represent it, so they read it as 59 or reject it.
