# NIST Handbook 44

One unit of measurement listed in NIST Handbook 44, Appendix C, General Tables of Units of Measurement, with its name, abbreviations, measurement system, and equivalent in SI units.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** yes
- **Description:** The name of the unit as Appendix C writes it, e.g. "avoirdupois pound", "short ton" or "foot".
- **Validation:**
    - length >= 1 and <= 50
    - one of the `name` values in [nist-handbook-44.json](nist-handbook-44.json) (review: non-standard rule)

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** Other names Appendix C gives the unit, e.g. "pole" and "perch" for the rod.
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 50

### Abbreviations

- **Type:** List string
- **Required:** no
- **Description:** The abbreviations Appendix C gives for the unit, e.g. `lb`, or `s ap` and `℈` for the apothecaries scruple. Some units, such as the long ton, have none.
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 10

### Quantity

- **Type:** string
- **Required:** yes
- **Description:** What the unit measures, e.g. `mass`.
- **Validation:**
    - one of: mass, length, volume, area

### System

- **Type:** string
- **Required:** yes
- **Description:** The system of units the unit belongs to, following Appendix C's tables, e.g. `avoirdupois` or `surveyors-chain`.
- **Validation:**
    - one of: metric, avoirdupois, troy, apothecaries, us-customary, surveyors-chain, us-survey, us-liquid, us-dry

### SI Value

- **Type:** float
- **Required:** no
- **Description:** How many of the quantity's SI unit (the kilogram for mass, the metre for length, the cubic metre for volume, the square metre for area) one unit equals, e.g. `0.45359237` for the avoirdupois pound. Used when that number is a finite decimal.
- **Validation:**
    - >= 0

### SI Ratio

- **Type:** string
- **Required:** no
- **Description:** How many of the quantity's SI unit one unit equals, as an exact fraction, e.g. `1200/3937` for the U.S. survey foot. Used when that number isn't a finite decimal.
- **Validation:**
    - matches `^[1-9][0-9]*/[1-9][0-9]*$`

## Validation

- All required fields must be present.
- Exactly one of SI Value and SI Ratio must be present (review: non-standard rule).
- Aliases, Abbreviations, Quantity, System, SI Value and SI Ratio must equal those of the entry with this Name in [nist-handbook-44.json](nist-handbook-44.json) (review: non-standard rule).

## Notes

### References

- NIST Handbook 44-2026, Appendix C, General Tables of Units of Measurement: https://www.nist.gov/system/files/documents/2025/12/30/appc-26-HB44-20251222.pdf
- NIST Handbook 44-2026 (the whole handbook): https://doi.org/10.6028/NIST.HB.44-2026
- Retirement of the U.S. survey foot, Federal Register, October 5, 2020, 85 FR 62698: https://www.govinfo.gov/content/pkg/FR-2020-10-05/pdf/2020-21902.pdf
- [nist-handbook-44.json](nist-handbook-44.json): the units of Appendix C, with each unit's name, aliases, abbreviations, quantity, system, and SI value (`si-value`) or SI ratio (`si-ratio`).

### Implementation hints

- All languages: load the units from [nist-handbook-44.json](nist-handbook-44.json) rather than hard-coding them, and update the file when NIST publishes a new edition.
- All languages: the JSON file has no IDs. Generate an ID for each entry when the entries are loaded.
- All languages: Name is unique across the data set. An abbreviation is not: `cwt`, `pt`, `qt` and `bbl` are each shared by two or more units (e.g. the liquid and the dry pint), so never look a unit up by abbreviation alone.
- All languages: every SI value in the file is exact. Each mass unit is defined from the kilogram or the avoirdupois pound (0.453 592 37 kg exactly), each length unit from the metre or the international foot (0.3048 m exactly), each volume unit from the cubic metre or the cubic inch (0.000016387064 m³ exactly), and each area unit from the square metre or the international foot. Values that Appendix C doesn't print in SI units (the centigram, decigram, dekagram, hectogram, long hundredweight, point and hand) are worked out exactly from its definitions.
- All languages: the `us-survey` units are based on the U.S. survey foot (1200/3937 m exactly), which NIST says should be avoided after December 31, 2022, except for historic and legacy applications. All other foot-based units use the international foot (0.3048 m exactly). The two differ by about 2 parts per million (about 3 mm per mile).
- All languages: a unit that appears in more than one table has one entry, in the first table it appears in. The grain is filed under `avoirdupois`, and the rod, furlong and mile under `us-customary`.
- All languages: abbreviations are taken from the definition tables, not the tables of equivalents, which print `ctw` for the short hundredweight and `oz` for the apothecaries ounce. The international nautical mile has no abbreviation, because Appendix C writes it as "mi", which would clash with the mile.
- All languages: the cord, cup, tablespoon, teaspoon and the two barrels come from the tables of equivalents. The liquid barrel (31 to 42 gallons), the heaped bushel and the bracketed British units are left out.
- All languages: square and cubic abbreviations use the superscripts `²` (U+00B2) and `³` (U+00B3), e.g. `cm²` and `cm³`, as NIST prints them.
- All languages: the are and hectare are also the square dekameter and square hectometer, which are their aliases. The square (building) comes from the tables of equivalents. The section and township are left out, because NIST marks them approximate.
- All languages: the PDF prints the apothecaries dram sign as `Ӡ` (U+04E0), a look-alike letter, and the micrometre's `µ` as `m`. The file stores `ʒ` (U+0292) and `µm`.
