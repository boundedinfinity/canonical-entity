# Email Address

An email address, such as `name@example.com`, with an optional display name for the person or mailbox it reaches.

## Identity

[ID](/docs/id/id.md)

## Fields

### Address

- **Type:** string
- **Required:** yes
- **Description:** The email address, e.g. `name@example.com`.
- **Validation:**
    - length >= 3 and <= 254
    - matches `` ^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$ ``
    - the part before `@` has at most 64 characters (review: non-standard rule)

### Name

- **Type:** string
- **Required:** no
- **Description:** The display name that goes with the address, e.g. "John Smith".
- **Validation:**
    - length >= 1 and <= 100

### Labels

- **Type:** List [Label](/docs/label/label.md)
- **Required:** no
- **Description:** Labels that categorize the address, e.g. "Work" or "Home".
- **Validation:**
    - if present, at least 1 element
    - each element unique (review: non-standard rule)

## Validation

- All required fields must be present.

## Notes

### References

- RFC 5321 (SMTP; address length limits): https://www.rfc-editor.org/rfc/rfc5321
- RFC 5322 (Internet message format; address syntax): https://www.rfc-editor.org/rfc/rfc5322
- WHATWG HTML, valid email address: https://html.spec.whatwg.org/multipage/input.html#valid-e-mail-address

### Implementation hints

- All languages: the domain part is case-insensitive, but the part before `@` may be case-sensitive. Compare domains ignoring case, and keep the part before `@` as entered.
- All languages: the pattern accepts only ASCII. Internationalized addresses (RFC 6531, e.g. `用户@例子.广告`) are rejected.
- Go: `net/mail.ParseAddress` reads the `Name <address>` form into a name and an address.
