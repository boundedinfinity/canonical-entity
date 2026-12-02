# Description

The description of an entity, written as plain text for people to read. Any entity can use it as a field's type, and that field can have its own **Description** line saying what is being described, e.g. "The description of the label."

## Shape

scalar

## Representation

- **Type:** string
- **Format:** plain text, 1 to 250 characters
- **Validation:**
    - length >= 1 and <= 250

## Notes

### Implementation hints

- All languages: length counts characters (Unicode code points), not bytes.
- All languages: trim whitespace from user input before validating.
