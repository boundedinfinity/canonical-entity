# Canonical Entities

Language-neutral descriptions of real-world concepts. Code models in any language are built from them.

## Language

**Angle**:
The amount of turn between two lines or directions, as an amount in an Angle Unit such as degrees or radians.
_Avoid_: rotation, bearing, heading

**Angle Unit**:
A unit that angle is measured in, such as the degree or the radian, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1 and UCUM give it.
_Avoid_: angular unit, unit of measure, UOM

**Area**:
How much surface something covers, as an amount in an Area Unit such as square metres or acres.
_Avoid_: surface, size

**Area Unit**:
A unit that area is measured in, such as the square metre or the acre, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1, NIST Handbook 44, the UK Weights and Measures Act 1985 and UCUM give it.
_Avoid_: surface unit, unit of measure, UOM

**Body Measurement**:
A set of measurements of a person's body, such as height, weight, waist girth and inside leg length.
_Avoid_: body dimensions, sizes, clothing size, measurements

**CDC Race and Ethnicity**:
One ethnicity code from the CDC Race and Ethnicity code set, such as Hispanic or Latino or Mexican, with its name and the broader code it falls under.
_Avoid_: CDCREC, race code, ethnicity code

**Canonical Entity**:
A concept made up of several named fields, such as a struct in Go or a class in Java. Each one is described in its own markdown document.
_Avoid_: Canonical kind, kind, model, spec

**Canonical Value**:
A value with no identity of its own that never changes and is equal to any other value with the same contents. It is a scalar with a format, a composite with a string form, or an enumeration.
_Avoid_: Simple type, canonical type, canonical kind

**Categorized Date**:
A Date paired with the Date Category that says what it marks, such as a birth date.
_Avoid_: event, typed date, life event

**Categorized Name**:
A person's Name paired with the Name Category that says what kind of name it is, such as a pen name or nickname.
_Avoid_: typed name, name entry, alias

**Country**:
A country or territory as a concept on its own, separate from any one coding standard. It has a name, any other names it's known by, and the entries that coding standards such as ISO 3166-1 give it.
_Avoid_: nation, country code, ISO country

**Country Subdivision**:
A principal subdivision of a Country, such as a state, province or region, as a concept on its own, separate from any one coding standard. It has a name, any other names it's known by, what its kind of subdivision is called, the Country it belongs to, and the entries that coding standards such as ISO 3166-2 give it.
_Avoid_: subdivision, region, state, province, ISO subdivision

**Date**:
A calendar day, with no time of day or time zone.
_Avoid_: day, calendar date, full-date

**Date Category**:
A kind of Date, such as Birth, Death or Marriage.
_Avoid_: date type, event type

**Date Range**:
A span of calendar days from a start date to an end date, both included, where either end may be open.
_Avoid_: period, interval, time span, date span

**Date Time**:
An exact moment, given as a date and time of day with its offset from UTC.
_Avoid_: timestamp, datetime, instant, moment

**Description**:
A short piece of plain text that says what something is or what it's for, written for people to read.
_Avoid_: summary, notes, comment, details

**Duration**:
A length of time, such as 2 hours or 1 year 2 months, not tied to any start or end.
_Avoid_: period, interval, time span

**Electric Current**:
The rate of flow of electric charge, as an amount in an Electric Current Unit such as amperes or milliamperes.
_Avoid_: amperage, current, amps

**Electric Current Unit**:
A unit that electric current is measured in, such as the ampere or the milliampere, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1 and UCUM give it.
_Avoid_: amperage unit, unit of measure, UOM

**Email Address**:
An email address, such as name@example.com, with an optional display name and labels.
_Avoid_: email, e-mail, mail address

**Ethnicity**:
An ethnic group a person identifies with, as a concept on its own, separate from any one coding standard. It has a name, a description, and the entries that coding standards such as OMB SPD 15, CDC Race and Ethnicity and the ONS 2021 ethnic groups give it.
_Avoid_: race, ethnic origin, nationality, heritage

**Geographic Coordinate**:
A position on the Earth given as latitude and longitude, with an optional altitude and accuracy, such as a GPS reading.
_Avoid_: GPS, GPS coordinate, location, lat/long, point

**HL7 Administrative Gender**:
One code from the HL7 FHIR AdministrativeGender value set: male, female, other or unknown.
_Avoid_: gender code, FHIR gender

**HL7 Language**:
One language code from the HL7 Terminology Languages value set, such as `de` for German, with its English name.
_Avoid_: HL7 language code, BCP 47 tag, FHIR language

**ID**:
A unique identifier, formatted as a random version 4 UUID, or the Nil UUID when no ID has been assigned yet. A new one can be generated, so an entity that uses it as its identity gets that identity made automatically.
_Avoid_: Id, UUID, GUID, key

**IEEE 260.1**:
One unit of measurement listed in IEEE 260.1, such as the pound, with its standard letter symbol.
_Avoid_: IEEE symbol, unit symbol, abbreviation

**ISO 3166-1**:
One entry in the ISO 3166-1 standard: a country or territory, with its alpha-2, alpha-3 and numeric codes and its English short and full names.
_Avoid_: ISO 3166 (the whole standard), country record, ISO country

**ISO 3166-2**:
One entry in the ISO 3166-2 standard: a principal subdivision, such as a state, province or region, of a country or territory listed in ISO 3166-1, with its code and name.
_Avoid_: subdivision code, region, state, province

**ISO 8559-1**:
One body measurement defined by the ISO 8559-1 standard for sizing clothes, such as waist girth or inside leg length.
_Avoid_: ISO 8559 (the whole series), size code

**ISO 639**:
One language in the ISO 639 standard, with its Set 1, Set 2 and Set 3 codes, its scope, its type and its English reference name.
_Avoid_: ISO 639-1, ISO 639-2, ISO 639-3 (the old parts), language code

**ISO/IEC 5218**:
One code from the ISO/IEC 5218 standard for a person's sex: not known, male, female or not applicable.
_Avoid_: ISO 5218, sex code

**Label**:
A user-defined name, with optional acronyms and a description, that can be attached to an entity to categorize it.
_Avoid_: Tag, category

**Label Group**:
A user-defined, named group of Labels, used to organize related labels together. A Label can belong to more than one Label Group.
_Avoid_: Tag group, category, label set

**Length**:
How long, wide, tall or far something is, as an amount in a Length Unit such as metres or feet.
_Avoid_: distance, size, dimension

**Language**:
A human language, such as English or German, as a concept on its own, separate from any one coding standard. It has a name, any other names it's known by, and the entries that coding standards such as ISO 639 give it.
_Avoid_: tongue, locale, language code, ISO language

**Length Unit**:
A unit that length is measured in, such as the metre or the foot, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1, NIST Handbook 44 and the UK Weights and Measures Act 1985 give it.
_Avoid_: distance unit, linear unit, unit of measure, UOM

**Mailing Address**:
A postal address for sending mail to a person or organization, in a form that works for any country, with optional labels and delivery instructions.
_Avoid_: postal address, street address, physical address, address

**Mass**:
How much matter something has, as an amount in a unit of mass such as kilograms or pounds.
_Avoid_: weight

**Mass Unit**:
A unit that mass is measured in, such as the kilogram or the pound, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1, NIST Handbook 44 and the UK Weights and Measures Act 1985 give it.
_Avoid_: weight unit, unit of measure, UOM

**NIST Handbook 44**:
One unit of measurement listed in NIST Handbook 44, Appendix C, such as the avoirdupois pound or the short ton, with its abbreviations, system of units and equivalent in SI units.
_Avoid_: HB 44, NIST unit, US customary unit

**Name**:
The name of a person, made of a given name, any middle names and a family name, with optional prefixes and suffixes. A person can have more than one, such as a legal name and a maiden name.
_Avoid_: person name, full name, legal name, display name

**Name Category**:
A kind of Name a person goes by, such as Legal, Nickname, Pen Name or Stage Name.
_Avoid_: name type, alias type

**OMB SPD 15**:
One of the seven minimum race and ethnicity categories in the US Statistical Policy Directive No. 15, such as Hispanic or Latino, with its definition.
_Avoid_: OMB category, race category, census race

**ONS Ethnic Group 2021**:
One of the 19 ethnic groups in the Census 2021 classification for England and Wales, such as White: Irish, with the high-level group it belongs to.
_Avoid_: census ethnicity, UK ethnic group, ONS ethnicity

**Partial Time**:
A time of day with no date and no offset from UTC, such as an opening hour.
_Avoid_: local time, wall time

**Person**:
Information about a person: the Categorized Names they go by, which one they prefer, and their email and mailing addresses.
_Avoid_: individual, human, contact, user

**Sex**:
A person's sex, as recorded on documents and in records, as a concept on its own, separate from any one coding standard. It has a name, a description, and the entries that coding standards such as HL7 Administrative Gender and ISO/IEC 5218 give it.
_Avoid_: gender, sex at birth

**Uniform Resource Identifier**:
A string that names or locates a resource, such as a web page or a mailbox, starting with a scheme such as https or mailto.
_Avoid_: URI, URL, link, web address, href

**UCUM**:
One unit of measure from the Unified Code for Units of Measure, such as `[lb_av]` for the avoirdupois pound, with its case-sensitive code, names and equivalent in SI units.
_Avoid_: UCUM code, unit code

**Time**:
A time of day with its offset from UTC, with no date.
_Avoid_: full-time, clock time

**UK Weights and Measures Act 1985**:
One unit of measurement defined in Schedule 1 of the UK Weights and Measures Act 1985, such as the pound or the stone, with its definition as the Act writes it and its equivalent in SI units.
_Avoid_: imperial unit, British unit, WMA unit

**URL**:
The address of a web resource, such as `https://example.com/page`, using the http or https scheme.
_Avoid_: Uniform Resource Locator, link, URI, web address, href

**Voltage**:
The electric potential difference between two points, as an amount in a Voltage Unit such as volts or millivolts.
_Avoid_: potential, tension, EMF

**Voltage Unit**:
A unit that voltage is measured in, such as the volt or the kilovolt, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1 and UCUM give it.
_Avoid_: electrical unit, unit of measure, UOM

**Volume**:
How much space something takes up or holds, as an amount in a Volume Unit such as litres or gallons.
_Avoid_: capacity, size

**Volume Unit**:
A unit that volume is measured in, such as the litre or the gallon, as a concept on its own, separate from any one standard. It has a name, a description, and the entries that standards such as IEEE 260.1, NIST Handbook 44, the UK Weights and Measures Act 1985 and UCUM give it.
_Avoid_: capacity unit, unit of measure, UOM

**Prefix**:
A title written before a person's name, such as Mister (Mr.) or Doctor (Dr.), to address or refer to them. It belongs to one Prefix Category.
_Avoid_: affix, title, honorific, salutation

**Prefix Category**:
A group of related Prefixes, such as Common, Honorific, Professional or Religious.
_Avoid_: affix category, prefix type

**Suffix**:
A designation written after a person's name, such as Junior (Jr.) or Doctor of Philosophy (PhD), that tells apart family members with the same name or shows a degree or professional standing. It belongs to one Suffix Category.
_Avoid_: affix, post-nominal, generational marker

**Suffix Category**:
A group of related Suffixes, such as Generational, Academic Degree or Professional.
_Avoid_: affix category, suffix type
