# Mailing Address

A postal address for sending mail to a person or organization, in a form that works for addresses in any country.

## Identity

[ID](/docs/id/id.md)

## Fields

### Name

- **Type:** string
- **Required:** no
- **Description:** The person the mail is for, e.g. "John Smith".
- **Validation:**
    - length >= 1 and <= 100

### Organization

- **Type:** string
- **Required:** no
- **Description:** The company or organization, e.g. "Example Inc.".
- **Validation:**
    - length >= 1 and <= 100

### Address Lines

- **Type:** List string
- **Required:** yes
- **Description:** Street, building, unit or PO box, in order, e.g. "123 Main St", "Apt 4".
- **Validation:**
    - at least 1 element and at most 4 (review: non-standard rule)
    - each element: length >= 1 and <= 100

### Dependent Locality

- **Type:** string
- **Required:** no
- **Description:** A neighbourhood, district or village inside the locality, used in countries such as the UK, Brazil and China.
- **Validation:**
    - length >= 1 and <= 100

### Locality

- **Type:** string
- **Required:** no
- **Description:** The city, town or post town, e.g. "Springfield".
- **Validation:**
    - length >= 1 and <= 100

### Subdivision

- **Type:** [Country Subdivision](/docs/location/country-subdivision.md)
- **Required:** no
- **Description:** The state, province or region, e.g. Illinois.
- **Validation:** none

### Postal Code

- **Type:** string
- **Required:** no
- **Description:** The postal code, e.g. `62701` or `SW1A 1AA`. Its format depends on the country.
- **Validation:**
    - length >= 1 and <= 20
    - matches `^[A-Za-z0-9][A-Za-z0-9 -]*$`

### Sorting Code

- **Type:** string
- **Required:** no
- **Description:** A sorting code that some countries use beside the postal code, e.g. France's CEDEX.
- **Validation:**
    - length >= 1 and <= 20

### Country

- **Type:** [Country](/docs/location/country.md)
- **Required:** yes
- **Description:** The country the address is in.
- **Validation:** none

### Delivery Instructions

- **Type:** List string
- **Required:** no
- **Description:** Notes for the carrier about delivering to this address, e.g. "Leave at the side door" or "Gate code 1234".
- **Validation:**
    - if present, at least 1 element
    - each element: length >= 1 and <= 250

### Labels

- **Type:** List [Label](/docs/label/label.md)
- **Required:** no
- **Description:** Labels that categorize the address, e.g. "Home" or "Billing".
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

## Validation

- All required fields must be present.
- Subdivision, if present, must have a Country equal to the address's Country (review: non-standard rule).

## Notes

### References

- UPU S42, International postal address components and templates, and the UPU's worldwide addressing resources (the POST*CODE database and the postal addressing systems of member countries): https://www.upu.int/en/Postal-Solutions/Programmes-Services/Addressing-Solutions
- ISO 19160-4, Addressing, international postal address components and template language: https://www.iso.org/standard/64242.html
- USPS Publication 28, Postal Addressing Standards (US addresses and the ZIP Code): https://pe.usps.com/text/pub28/welcome.htm
- Google address data, per-country address formats and postal code patterns: https://chromium-i18n.appspot.com/ssl-address
- GeoNames country info, per-country postal code schemes (CC BY 4.0): https://download.geonames.org/export/dump/countryInfo.txt
- [mailing-address.json](mailing-address.json): for each ISO 3166-1 country, the address format (field order and line breaks), required fields, uppercase fields, local names for fields, and the postal code scheme, pattern and examples. Formats, field rules, patterns and examples come from Google address data; schemes come from GeoNames (`#` is a digit, `@` is a letter).

### Implementation hints

- All languages: which fields a country requires, the order they're printed in, and the postal code scheme all depend on the country. Load them from [mailing-address.json](mailing-address.json) rather than hard-coding them.
- All languages: store fields as entered, in the local script. Format for printing only when the address is displayed or sent.
- All languages: the Postal Code rule here only checks basic characters. Check the country's own pattern as well, e.g. a US ZIP Code is `^\d{5}(-\d{4})?$`.
- All languages: Delivery Instructions aren't part of the address format, so they're never printed in the address block. Send them to the carrier separately.
