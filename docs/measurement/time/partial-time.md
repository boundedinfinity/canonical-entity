# Partial Time

A time of day with no date and no offset from UTC, written as in RFC 3339, e.g. `14:30:00`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** RFC 3339 `partial-time`: two-digit hour, minute and second separated by colons, with an optional fraction of a second of 1 to 9 digits, e.g. `14:30:00` or `08:15:00.250`
- **Validation:**
    - matches `^([01][0-9]|2[0-3]):[0-5][0-9]:([0-5][0-9]|60)(\.[0-9]{1,9})?$`

## Examples

- Valid: `14:30:00`
- Valid: `08:15:00.250`
- Invalid: `14:30` (no seconds)
- Invalid: `14:30:00Z` (has an offset)
- Invalid: `24:00:00` (hour out of range)

## Notes

### References

- RFC 3339, Date and Time on the Internet: Timestamps, section 5.6: https://www.rfc-editor.org/rfc/rfc3339#section-5.6

### Implementation hints

- All languages: with no offset, a Partial Time isn't a moment; the same value happens at a different moment in each time zone.
- All languages: second `60` is a leap second. See [Time](time.md).
