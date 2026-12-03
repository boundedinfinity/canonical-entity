# Uniform Resource Identifier

A string that identifies a resource, such as a web page, a file or a mailbox, written as in RFC 3986, e.g. `https://example.com/docs?page=2#top` or `mailto:name@example.com`.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** an RFC 3986 `URI`: a scheme, a colon, then the scheme-specific part, with an optional `?query` and `#fragment`, in ASCII only with any other character percent-encoded, e.g. `https://example.com/docs?page=2#top`
- **Validation:**
    - length >= 1 and <= 8000
    - matches `^[A-Za-z][A-Za-z0-9+.-]*:[!#$%&'()*+,\-./0-9:;=?@A-Z\[\]_a-z~]*$`
    - must match the `URI` grammar of RFC 3986, section 3 (review: non-standard rule)

Relative references, such as `../docs/page.html` or `#top`, aren't valid: a scheme is always required.

## Examples

- Valid: `https://example.com/docs?page=2#top`
- Valid: `mailto:name@example.com`
- Valid: `urn:isbn:0451450523`
- Valid: `https://example.com/caf%C3%A9` (non-ASCII character percent-encoded)
- Invalid: `example.com/docs` (no scheme)
- Invalid: `../docs/page.html` (relative reference)
- Invalid: `https://example.com/café` (not ASCII)
- Invalid: `https://example.com/a b` (space)
- Invalid: `https://example.com/%G1` (bad percent-encoding)

## Operations

### Scheme

- **Inputs:** none
- **Outputs:** string
- **Description:** Returns the scheme, lowercased, e.g. `HTTPS://example.com` → `https`.

### Normalize

- **Inputs:** none
- **Outputs:** [Uniform Resource Identifier](uniform-resource-identifier.md)
- **Description:** Returns the URI in RFC 3986's syntax-based normal form (section 6.2.2): the scheme and host lowercased, percent-encoding hex digits uppercased, percent-encoded unreserved characters decoded, and `.` and `..` path segments removed, e.g. `HTTPS://Example.com/a/../%7euser` → `https://example.com/~user`.

## Notes

### References

- RFC 3986, Uniform Resource Identifier (URI): Generic Syntax: https://www.rfc-editor.org/rfc/rfc3986
- RFC 3987, Internationalized Resource Identifiers (IRIs): https://www.rfc-editor.org/rfc/rfc3987
- RFC 9110, HTTP Semantics, section 4.1 (URI length): https://www.rfc-editor.org/rfc/rfc9110#section-4.1

### Implementation hints

- All languages: compare URIs after Normalize, so `HTTPS://Example.com/%7euser` equals `https://example.com/~user`.
- All languages: a URL is a URI that also says how to reach the resource, e.g. `https:`. Every URL in common use is a valid value here.
- Go: `net/url.Parse` accepts more than RFC 3986 allows. Check the result's `Scheme` is set, and validate with the regex too.
