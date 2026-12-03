# UK Weights and Measures Act 1985

One unit of measurement defined in Schedule 1 of the UK Weights and Measures Act 1985, with its name, its definition as written in the Act, the Part of the Schedule it's in, and its equivalent in SI units.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the unit as the Act writes it, in normal capitalization, e.g. "Pound" or "Ounce troy".
- **Validation:**
    - length >= 1 and <= 50
    - one of the `name` values in [uk-weights-and-measures-act-1985.json](uk-weights-and-measures-act-1985.json) (review: non-standard rule)

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** Other names the Act gives the unit, e.g. "metric tonne" for Tonne.
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 50

### Definition

- **Type:** string
- **Required:** yes
- **Description:** The unit's definition as written in the Act, e.g. "14 pounds" for Stone.
- **Validation:**
    - length >= 1 and <= 200

### Quantity

- **Type:** string
- **Required:** yes
- **Description:** What the unit measures, e.g. `mass`.
- **Validation:**
    - one of: mass, length, volume, area

### Part

- **Type:** string
- **Required:** yes
- **Description:** The Part of Schedule 1 the unit is in. Units in Part VI "may not be used for trade except as supplementary indications".
- **Validation:**
    - one of: I, II, III, IV, V, VI

### SI Value

- **Type:** float
- **Required:** no
- **Description:** How many of the quantity's SI unit (the kilogram for mass, the metre for length, the cubic metre for volume, the square metre for area) one unit equals, worked out exactly from the Definition, e.g. `6.35029318` for Stone. Used when that number is a finite decimal.
- **Validation:**
    - >= 0

### SI Ratio

- **Type:** string
- **Required:** no
- **Description:** How many of the quantity's SI unit one unit equals, as an exact fraction, e.g. `454609/7680000000000` for the Minim. Used when that number isn't a finite decimal.
- **Validation:**
    - matches `^[1-9][0-9]*/[1-9][0-9]*$`

## Validation

- All required fields must be present.
- Exactly one of SI Value and SI Ratio must be present (review: non-standard rule).
- Aliases, Definition, Quantity, Part, SI Value and SI Ratio must equal those of the entry with this Name in [uk-weights-and-measures-act-1985.json](uk-weights-and-measures-act-1985.json) (review: non-standard rule).

## Notes

### References

- Weights and Measures Act 1985, Schedule 1, Definitions of Units of Measurement: https://www.legislation.gov.uk/ukpga/1985/72/schedule/1. The data is taken from the revised text, up to date with all changes in force on or before 27 November 2026.
- Schedule 1 is to be omitted by 2025 c. 20 s. 11(3), which was not yet in force on that date.
- [uk-weights-and-measures-act-1985.json](uk-weights-and-measures-act-1985.json): the units of Schedule 1, with each unit's name, aliases, definition, quantity, Part, and SI value (`si-value`) or SI ratio (`si-ratio`).

### Implementation hints

- All languages: load the units from [uk-weights-and-measures-act-1985.json](uk-weights-and-measures-act-1985.json) rather than hard-coding them.
- All languages: the JSON file has no IDs. Generate an ID for each entry when the entries are loaded.
- All languages: Name is unique across the data set. Tonne and Metric ton are separate entries, in different Parts, even though both equal 1000 kilograms.
- All languages: the Act defines most units in terms of others (Stone = 14 pounds, Pound = 0.453 592 37 kilogram), so every SI value is exact. A value that isn't a finite decimal, such as the Minim's, is given as an SI Ratio.
- All languages: the Kilogram's and Metre's Definitions hold only the opening phrase of the Act's definitions, which go on to define them by the Planck constant and the speed of light. The Square metre's and Cubic metre's Definitions are given in full.
- All languages: Part I's imperial entries were omitted on 1 October 1995 (S.I. 1994/2867, reg. 6(5)(a)) and aren't in the file. The imperial length units are now in Part VI.
- All languages: Part II's imperial entries were omitted on 1 October 1995 (S.I. 1994/2867, reg. 6(5)(a)) and aren't in the file. The imperial area units are now in Part VI.
- All languages: the five litre units appear in both Part III and Part IV; each has one entry, in Part III. Part IV's imperial gallon, quart, gill and fluid ounce were omitted (1 October 1995 and 1 January 2000); the Gallon, Quart, Gill and Fluid ounce in the file are the Part VI ones.
- All languages: the Ton here is 2240 pounds, the long ton, not the US short ton.
