# HL7 Language

One language code from the HL7 Terminology Languages value set, such as `de` or `haw`, with its English name.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** string
- **Required:** yes
- **Description:** The language code, e.g. `de`. It's the ISO 639-1 two-letter code where the language has one, and the ISO 639-2 three-letter terminology code otherwise.
- **Validation:**
    - matches `^[a-z]{2,3}$`
    - one of the `code` values in [hl7-language.json](hl7-language.json) (review: non-standard rule)

### Name

- **Type:** string
- **Required:** yes
- **Description:** The English display name of the code, as the value set gives it, e.g. "German" or "Adyghe; Adygei".
- **Validation:**
    - length >= 1 and <= 100

## Validation

- All required fields must be present.
- Name must equal the `name` of the entry with this Code in [hl7-language.json](hl7-language.json) (review: non-standard rule).

## Notes

### References

- HL7 Terminology (THO), Languages value set: https://terminology.hl7.org/en/ValueSet-Languages.html
- Canonical URL `http://terminology.hl7.org/ValueSet/Languages`, version 1.0.0. The codes come from the code system `urn:ietf:bcp:47`.
- HL7 Terminology is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation: https://terminology.hl7.org/license.html
- [hl7-language.json](hl7-language.json): the 485 codes and their English names, in the value set's order.

### Implementation hints

- All languages: load the entries from [hl7-language.json](hl7-language.json) rather than hard-coding them.
- All languages: the JSON file has no IDs. Generate an ID for each entry when the entries are loaded.
- All languages: codes are lowercase. Lowercase input before validating, so `DE` from other systems is read as `de`.
- All languages: full BCP 47 tags such as `en-US` aren't codes in this value set; only the bare language subtag, e.g. `en`, is.
- All languages: some names list several names separated by `; `, e.g. "Asturian; Bable; Leonese; Asturleonese". Keep them as they are.
