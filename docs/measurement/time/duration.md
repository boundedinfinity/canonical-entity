# Duration

A length of time, such as 1 year 2 months or 90 minutes, written as in RFC 3339 Appendix A, e.g. `P1Y2M` or `PT90M`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** RFC 3339 Appendix A `duration`: `P`, then years (`Y`), months (`M`) and days (`D`) in that order, optionally followed by `T` and hours (`H`), minutes (`M`) and seconds (`S`) in that order; or `P` and a number of weeks (`W`) on its own. Each unit after the first given in its part must follow without gaps (e.g. `P1Y2M`, not `P1Y2D`). Whole numbers only, uppercase only, e.g. `P1Y2M10DT2H30M`
- **Validation:**
    - matches `^P(([0-9]+Y([0-9]+M([0-9]+D)?)?|[0-9]+M([0-9]+D)?|[0-9]+D)(T([0-9]+H([0-9]+M([0-9]+S)?)?|[0-9]+M([0-9]+S)?|[0-9]+S))?|T([0-9]+H([0-9]+M([0-9]+S)?)?|[0-9]+M([0-9]+S)?|[0-9]+S)|[0-9]+W)$`

## Examples

- Valid: `P1Y2M10DT2H30M`
- Valid: `PT90M`
- Valid: `P3W`
- Invalid: `P` (empty)
- Invalid: `PT` (empty time part)
- Invalid: `P1W2D` (weeks mixed with days)
- Invalid: `P1Y2D` (skips months; Appendix A doesn't allow gaps)
- Invalid: `PT1.5H` (fraction)
- Invalid: `p1d` (lowercase)

## Notes

### References

- RFC 3339, Date and Time on the Internet: Timestamps, Appendix A (ISO 8601 collected ABNF): https://www.rfc-editor.org/rfc/rfc3339#appendix-A

### Implementation hints

- All languages: years, months and days don't have a fixed length (a month is 28 to 31 days, a day can be 23 or 25 hours across a daylight saving change), so a Duration can only be turned into seconds against a starting [Date Time](date-time.md).
- All languages: `PT90M` and `PT1H30M` are different values with the same length. Compare lengths only against a starting point.
