# Geographic Coordinate

A position on the Earth's surface as a latitude and longitude on the WGS 84 datum used by GPS, with an optional altitude and accuracy, e.g. `geo:40.6892,-74.0445`.

## Fields

### Latitude

- **Type:** float
- **Required:** yes
- **Description:** Decimal degrees north (+) or south (−) of the equator, e.g. `40.6892`.
- **Validation:**
    - >= -90
    - <= 90

### Longitude

- **Type:** float
- **Required:** yes
- **Description:** Decimal degrees east (+) or west (−) of the prime meridian, e.g. `-74.0445`.
- **Validation:**
    - >= -180
    - <= 180

### Altitude

- **Type:** float
- **Required:** no
- **Description:** Metres above (+) or below (−) the WGS 84 ellipsoid, as GPS reports it, e.g. `93.5`.
- **Validation:** none

### Accuracy

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** The radius of uncertainty around the position, e.g. `5 m`.
- **Validation:**
    - Amount > 0 (review: non-standard rule)

## Validation

- All required fields must be present.

## Representation

- **Format:** an RFC 5870 `geo` URI: `geo:`, the latitude, a comma, the longitude, then optionally a comma and the altitude in metres, then optionally `;u=` and the accuracy in metres, e.g. `geo:40.6892,-74.0445,93.5;u=5`
- **Validation:**
    - matches `^geo:-?[0-9]{1,2}(\.[0-9]+)?,-?[0-9]{1,3}(\.[0-9]+)?(,-?[0-9]+(\.[0-9]+)?)?(;u=[0-9]+(\.[0-9]+)?)?$`
    - latitude, longitude and accuracy within the ranges of their fields (review: non-standard rule)

Other RFC 5870 parameters, such as `crs=`, aren't part of this format.

## Operations

### Parse

- **Inputs:** string
- **Outputs:** [Geographic Coordinate](geographic-coordinate.md)
- **Description:** Reads the written form, e.g. `geo:40.6892,-74.0445;u=5`, into a Geographic Coordinate, with Accuracy in metres. Fails if the string doesn't match the format.

### Distance

- **Inputs:** [Geographic Coordinate](geographic-coordinate.md)
- **Outputs:** [Length](/docs/measurement/length/length.md)
- **Description:** Returns the shortest distance along the surface of the WGS 84 ellipsoid between the two positions, in metres, using Vincenty's or Karney's method. Altitude is ignored.

## Notes

### References

- NGA, World Geodetic System 1984 (WGS 84): https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84
- RFC 5870, A Uniform Resource Identifier for Geographic Locations ('geo' URI): https://www.rfc-editor.org/rfc/rfc5870
- ISO 6709, Standard representation of geographic point location by coordinates: https://www.iso.org/standard/75147.html
- GPS.gov: https://www.gps.gov/

### Implementation hints

- All languages: keep latitude first. Many formats, such as GeoJSON, put longitude first.
- All languages: altitude is above the ellipsoid, not above sea level, and the two can differ by up to about 100 m.
- All languages: Longitude `180` and `-180` are the same meridian.
- All languages: when writing the representation, convert Accuracy to metres first.
