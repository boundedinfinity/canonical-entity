# ID

A unique identifier, formatted as a version 4 UUID.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** UUID version 4, or the Nil UUID `00000000-0000-0000-0000-000000000000`, lowercase hex with hyphens, e.g. `f47ac10b-58cc-4372-a567-0e02b2c3d479`
- **Validation:**
    - matches `^([0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}|00000000-0000-0000-0000-000000000000)$`

The Nil UUID means no ID has been assigned yet. It is the only way an unassigned ID is represented, and it is never produced for an assigned one.

## Examples

- Valid: `f47ac10b-58cc-4372-a567-0e02b2c3d479`
- Valid: `00000000-0000-0000-0000-000000000000` (the Nil UUID, unassigned)
- Invalid: `f47ac10b58cc4372a5670e02b2c3d479` (no hyphens)
- Invalid: `F47AC10B-58CC-4372-A567-0E02B2C3D479` (uppercase)
- Invalid: `f47ac10b-58cc-1372-a567-0e02b2c3d479` (version 1, not version 4)
- Invalid: `not-a-uuid` (not a UUID)

## Generation

A new value is a random UUID version 4, generated with a cryptographically secure random source. Generation never produces the Nil UUID.

## Operations

### Random

- **Inputs:** none
- **Outputs:** [ID](id.md)
- **Description:** Returns a new random UUID version 4, as described under Generation.

### Zero

- **Inputs:** none
- **Outputs:** [ID](id.md)
- **Description:** Returns the Nil UUID, the ID of something that has not been assigned an ID yet.

## Notes

### References

- UUID version 4 (random) and the Nil UUID are defined by RFC 9562, which obsoletes RFC 4122: https://www.rfc-editor.org/rfc/rfc9562

### Implementation hints

- Go: use the standard library `uuid` package.
- All languages: lowercase input before validating, so uppercase IDs from other systems are accepted when read but never stored.
