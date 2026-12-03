# UCUM

One unit of measure from the Unified Code for Units of Measure (UCUM), with its case-sensitive code, names, print symbol, class, and equivalent in SI units, and whether that equivalent is a multiple of π.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** string
- **Required:** yes
- **Description:** The unit's case-sensitive UCUM code, e.g. `[lb_av]` for the avoirdupois pound or `kg` for the kilogram.
- **Validation:**
    - length >= 1 and <= 20
    - one of the `code` values in [ucum.json](ucum.json) (review: non-standard rule)

### Case-Insensitive Code

- **Type:** string
- **Required:** yes
- **Description:** The unit's case-insensitive UCUM code, for systems that can't keep upper and lower case apart, e.g. `[LB_AV]`.
- **Validation:**
    - length >= 1 and <= 20

### Name

- **Type:** string
- **Required:** yes
- **Description:** The first name UCUM gives the unit, e.g. "short ton".
- **Validation:**
    - length >= 1 and <= 50

### Aliases

- **Type:** List string
- **Required:** no
- **Description:** The other names UCUM gives the unit, e.g. "U.S. ton".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 50

### Print Symbol

- **Type:** string
- **Required:** no
- **Description:** The symbol UCUM gives for printing the unit, e.g. `lb`. Most customary units have none.
- **Validation:**
    - length >= 1 and <= 10

### Quantity

- **Type:** string
- **Required:** yes
- **Description:** What the unit measures, e.g. `mass`.
- **Validation:**
    - one of: mass, length, volume, area, angle, voltage, electric-current

### Class

- **Type:** string
- **Required:** yes
- **Description:** The UCUM class the unit belongs to, e.g. `avoirdupois`. Base units and prefixed units are `si`.
- **Validation:**
    - one of: si, iso1000, const, intcust, us-lengths, brit-length, us-volumes, brit-volumes, avoirdupois, troy, apoth, typeset, clinical, misc

### Metric

- **Type:** bool
- **Required:** yes
- **Description:** Whether the unit can take an SI prefix, e.g. true for the gram, false for the pound.
- **Validation:** none

### SI Value

- **Type:** float
- **Required:** no
- **Description:** How many of the quantity's SI unit (the kilogram for mass, the metre for length, the cubic metre for volume, the square metre for area, the radian for angle, the volt for voltage, the ampere for electric current) one unit equals, e.g. `0.45359237` for `[lb_av]`. Used when that number is a finite decimal.
- **Validation:**
    - >= 0

### SI Ratio

- **Type:** string
- **Required:** no
- **Description:** How many of the quantity's SI unit one unit equals, as an exact fraction, e.g. `1200/3937` for `[ft_us]`. Used when that number isn't a finite decimal.
- **Validation:**
    - matches `^[1-9][0-9]*/[1-9][0-9]*$`

### Pi Multiple

- **Type:** bool
- **Required:** no
- **Description:** Whether the unit's size is its SI Value or SI Ratio times π, e.g. true for `deg`, whose SI Ratio is `1/180`. Absent means false.
- **Validation:** none

## Validation

- All required fields must be present.
- Exactly one of SI Value and SI Ratio must be present (review: non-standard rule).
- Case-Insensitive Code, Name, Aliases, Print Symbol, Quantity, Class, Metric, SI Value, SI Ratio and Pi Multiple must equal those of the entry with this Code in [ucum.json](ucum.json) (review: non-standard rule).

## Notes

### References

- The codes are UCUM codes, from the Unified Code for Units of Measure: https://ucum.org/ucum
- UCUM essence data file, version 2.2, revision date 2024-06-17: https://raw.githubusercontent.com/ucum-org/ucum/main/ucum-essence.xml
- [ucum.json](ucum.json): the UCUM mass, length, volume, area, angle, voltage and electric current units, with each unit's codes, name, aliases, print symbol, quantity, class, metric flag, SI value (`si-value`) or SI ratio (`si-ratio`), and Pi Multiple flag (`pi-multiple`) where it's true.

### Implementation hints

- All languages: load the units from [ucum.json](ucum.json) rather than hard-coding them, and update the file when UCUM publishes a new version.
- All languages: the JSON file has no IDs. Generate an ID for each entry when the entries are loaded.
- All languages: Code is unique across the data set; Name is not (UCUM has an international, a U.S. survey and a British "foot"). Look units up by Code.
- All languages: the prefixed units (`mg`, `cg`, `dg`, `dag`, `hg`, `kg`, `nm`, `um`, `mm`, `cm`, `dm`, `dam`, `hm`, `km`, and `mL`, `cL`, `dL`, `daL`, `hL`, `kL` on the litre `L`, `mrad`, `urad` on the radian `rad`, `nV`, `uV`, `mV`, `kV`, `MV` on the volt `V`, and `nA`, `uA`, `mA`, `kA` on the ampere `A`) the hectare `har` and decare `daar` on the are `ar`, and the square and cubic units (`mm2`, `cm2`, `dm2`, `m2`, `km2`, `mm3`, `cm3`, `dm3`, `m3`, which are UCUM unit expressions) aren't listed in UCUM itself. They're built from UCUM prefixes and units, and are included so other documents can link to them. They have Metric false, because UCUM doesn't allow a second prefix. UCUM's code for micro is `u`, so the micrometre is `um`, the microradian `urad`, the microvolt `uV` and the microampere `uA`, and their print symbols use the Greek letter `μ` (U+03BC).
- All languages: SI values are worked out exactly from UCUM's definitions, which give each unit in terms of another (e.g. `[ft_i]` = 12 `[in_i]`). The light-year is the speed of light × one Julian year (365.25 days).
- All languages: UCUM's `volume`, `fluid volume` and `dry volume` properties are all stored as Quantity `volume`.
- All languages: UCUM's `action area` property (the barn) is stored as `area`. The circular mil (`[cml_i]`) is left out because it's defined with π and has no exact decimal or fraction; the high and low power fields (`[HPF]`, `[LPF]`) are left out because they're dimensionless counts, not areas.
- All languages: UCUM defines the degree, minute, second, gon and circle with π, so their sizes are stored as a fraction with Pi Multiple true: degree `1/180`, minute `1/10800`, second `1/648000`, gon `1/200`, circle `2`. The solid angle units (`sr`, `sph`) are left out.
- All languages: UCUM's `electric potential` property is stored as Quantity `voltage`. The bel-volt levels (`B[V]`, `B[mV]`, `B[uV]`, `B[10.nV]`) are left out because they're logarithmic.
- All languages: UCUM's `electric current` property is stored as Quantity `electric-current`. The biot (`Bi`), a CGS unit of 10 A, is left out.
- All languages: UCUM has two codes for the litre, `l` and `L`; both are kept.
- All languages: UCUM's name for `[gal_us]`, "Queen Anne's wine gallon", has a non-breaking space in the source; it's stored as a normal space.
- All languages: UCUM's print symbols for the electron mass, proton mass and metric carat use subscripts, and the gon's uses a superscript (`<sup>g</sup>`), so they're left out.
- All languages: Code is case-sensitive: `[lb_av]` is valid and `[LB_AV]` isn't. Use Case-Insensitive Code only where case can't be kept.
