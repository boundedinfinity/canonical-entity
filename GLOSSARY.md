# Canonical Entities

Language-neutral descriptions of real-world concepts. Code models in any language are built from them.

## Language

**Canonical Entity**:
A concept made up of several named fields, such as a struct in Go or a class in Java. Each one is described in its own markdown document.
_Avoid_: Canonical kind, kind, model, spec

**Canonical Value**:
A value with no identity of its own that never changes and is equal to any other value with the same contents. It is a scalar with a format, a composite with a string form, or an enumeration.
_Avoid_: Simple type, canonical type, canonical kind

**Country**:
A country or territory as a concept on its own, separate from any one coding standard. It has a name, any other names it's known by, and the entries that coding standards such as ISO 3166-1 give it.
_Avoid_: nation, country code, ISO country

**Country Subdivision**:
A principal subdivision of a Country, such as a state, province or region, as a concept on its own, separate from any one coding standard. It has a name, any other names it's known by, what its kind of subdivision is called, the Country it belongs to, and the entries that coding standards such as ISO 3166-2 give it.
_Avoid_: subdivision, region, state, province, ISO subdivision

**Description**:
A short piece of plain text that says what something is or what it's for, written for people to read.
_Avoid_: summary, notes, comment, details

**Email Address**:
An email address, such as name@example.com, with an optional display name and labels.
_Avoid_: email, e-mail, mail address

**ID**:
A unique identifier, formatted as a random version 4 UUID, or the Nil UUID when no ID has been assigned yet. A new one can be generated, so an entity that uses it as its identity gets that identity made automatically.
_Avoid_: Id, UUID, GUID, key

**ISO 3166-1**:
One entry in the ISO 3166-1 standard: a country or territory, with its alpha-2, alpha-3 and numeric codes and its English short and full names.
_Avoid_: ISO 3166 (the whole standard), country record, ISO country

**ISO 3166-2**:
One entry in the ISO 3166-2 standard: a principal subdivision, such as a state, province or region, of a country or territory listed in ISO 3166-1, with its code and name.
_Avoid_: subdivision code, region, state, province

**Label**:
A user-defined name, with optional acronyms and a description, that can be attached to an entity to categorize it.
_Avoid_: Tag, category

**Label Group**:
A user-defined, named group of Labels, used to organize related labels together. A Label can belong to more than one Label Group.
_Avoid_: Tag group, category, label set

**Mailing Address**:
A postal address for sending mail to a person or organization, in a form that works for any country, with optional labels and delivery instructions.
_Avoid_: postal address, street address, physical address, address
