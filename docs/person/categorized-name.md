# Categorized Name

A person's [Name](name.md) together with its [Name Category](name-category.md), such as "Mark Twain" as a Pen Name or "Bob" as a Nickname.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** [Name](name.md)
- **Required:** yes
- **Description:** The name itself.
- **Validation:** none

### Category

- **Type:** [Name Category](name-category.md)
- **Required:** yes
- **Description:** What kind of name it is, e.g. Pen Name.
- **Validation:** none

## Validation

- All required fields must be present.

## Notes

### Implementation hints

- All languages: a person can have several Categorized Names, including more than one in the same category, such as two nicknames.
