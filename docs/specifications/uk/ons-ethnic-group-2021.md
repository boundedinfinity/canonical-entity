# ONS Ethnic Group 2021

One of the 19 ethnic groups in the Office for National Statistics' Census 2021 classification for England and Wales, such as "White: Irish", with the high-level group it belongs to.

## Identity

[ID](/docs/id/id.md)

## Fields

### Code

- **Type:** integer
- **Required:** yes
- **Description:** The group's code in ONS classification 20b, e.g. `14`.
- **Validation:**
    - >= 1
    - <= 19

### Name

- **Type:** string
- **Required:** yes
- **Description:** The group's label, as ONS writes it, e.g. "White: Irish".
- **Validation:**
    - length >= 1 and <= 100

### Group Code

- **Type:** integer
- **Required:** yes
- **Description:** The code of the high-level group it belongs to, in ONS classification 6a, e.g. `4`.
- **Validation:**
    - >= 1
    - <= 5

### Group Name

- **Type:** string
- **Required:** yes
- **Description:** The high-level group's label, e.g. "White".
- **Validation:**
    - one of: Asian, Asian British or Asian Welsh; Black, Black British, Black Welsh, Caribbean or African; Mixed or Multiple ethnic groups; White; Other ethnic group (review: non-standard rule)

## Validation

- All required fields must be present.
- Name, Group Code and Group Name must equal the `name`, `group-code` and `group-name` of the entry with this Code in [ons-ethnic-group-2021.json](ons-ethnic-group-2021.json) (review: non-standard rule).

## Notes

### References

- Office for National Statistics, Census 2021 dictionary, Ethnic group: https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/ethnicgroupnationalidentitylanguageandreligionvariablescensus2021/ethnicgroup
- ONS ethnic group classifications 20b and 6a: https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/ethnicgroupnationalidentitylanguageandreligionvariablescensus2021/ethnicgroup/classifications
- [ons-ethnic-group-2021.json](ons-ethnic-group-2021.json): the 19 groups, with each one's `code`, `name`, `group-code` and `group-name`.

### Implementation hints

- All languages: load the entries from [ons-ethnic-group-2021.json](ons-ethnic-group-2021.json) rather than hard-coding them. The JSON file has no IDs; generate one for each entry when loading.
- All languages: the census defines ethnic group as the group a person feels they belong to, which could be based on culture, family background, identity or physical appearance. Census respondents chose one group.
- All languages: ONS's "Does not apply" code (`-8`) is a statistical output code, not an ethnic group, so it's left out.
- All languages: this is the England and Wales list. Scotland's and Northern Ireland's censuses use different lists, which would be their own documents.
