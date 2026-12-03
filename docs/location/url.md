# URL

A Uniform Resource Locator: the address of a resource on the web, such as `https://example.com/docs/page?id=7`, written in its canonical form.

## Shape

scalar

## Representation

- **Type:** string
- **Format:** an `http` or `https` URL as the WHATWG URL Standard serializes it: lowercase scheme and host, non-ASCII hosts in punycode and other non-ASCII characters percent-encoded, no credentials, no default port, and a path of at least `/`, e.g. `https://example.com/docs/page?id=7`
- **Validation:**
    - length >= 1 and <= 2048
    - matches `^https?://([a-z0-9.-]+|\[[0-9a-f:.]+\])(:[0-9]{1,5})?/[!#$%&'()*+,\-./0-9:;=?@A-Z\[\]_a-z~]*$`
    - parsing it with the WHATWG URL parser succeeds and serializes back to exactly the same string (review: non-standard rule)

## Examples

- Valid: `https://example.com/`
- Valid: `https://example.com/docs/page?id=7#intro`
- Valid: `http://[::1]:8080/health`
- Valid: `https://xn--bcher-kva.example/` (bücher.example in punycode)
- Invalid: `https://example.com` (no path; the canonical form is `https://example.com/`)
- Invalid: `HTTPS://Example.com/` (uppercase scheme and host)
- Invalid: `https://example.com:443/` (default port for https)
- Invalid: `https://user:pass@example.com/` (credentials)
- Invalid: `ftp://example.com/file` (not http or https)
- Invalid: `https://example.com/a b` (space not percent-encoded)

## Notes

### References

- WHATWG URL Living Standard: https://url.spec.whatwg.org/
- Uniform Resource Identifier (URI): Generic Syntax, RFC 3986: https://www.rfc-editor.org/rfc/rfc3986
- HTTP Semantics, RFC 9110, section 4.2 (http and https URIs): https://www.rfc-editor.org/rfc/rfc9110#section-4.2

### Implementation hints

- All languages: to accept looser input, parse it with a WHATWG-compliant parser and store the serialized result, so `HTTPS://Example.COM` is read as `https://example.com/`.
- JavaScript: `new URL(s).href` gives the WHATWG serialization.
- Go: `net/url` follows RFC 3986, not WHATWG, so check the canonical form separately.
- Python: `urllib.parse` isn't WHATWG-compliant; use a WHATWG library such as `ada-url`.
- All languages: show punycode hosts decoded to Unicode for display only; store the punycode form.
