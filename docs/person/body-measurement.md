# Body Measurement

A person's body measurements, such as height, weight, waist girth and inside leg length. The girths and lengths are each a [Length](/docs/measurement/length/length.md) defined by [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md), used for fitting clothing.

## Fields

### Height

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** How tall the person is, standing, e.g. `1.75 m`.
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Weight

- **Type:** [Mass](/docs/measurement/mass/mass.md)
- **Required:** no
- **Description:** How much the person weighs, e.g. `70.5 kg`.
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Neck Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the neck, just below the Adam's apple and over the base of the neck at the back. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Shoulder Width

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Across the back from one shoulder point to the other. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Chest Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the fullest part of the chest or bust, under the arms, with the tape level. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Under Bust Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the ribcage directly under the bust. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Waist Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the natural waist, the narrowest part of the torso between the ribs and the hips. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Hip Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the fullest part of the hips and buttocks, with the tape level. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Arm Length

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** From the shoulder point, over the slightly bent elbow, to the wrist bone. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Upper Arm Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the fullest part of the upper arm, between the shoulder and the elbow. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Wrist Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the wrist, over the wrist bone. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Inside Leg Length

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** From the crotch to the floor along the inside of the leg, the inseam. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Outside Leg Length

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** From the waist to the floor along the side of the body. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Thigh Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the fullest part of the upper thigh, just below the crotch. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Head Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the head, above the eyebrows and ears and over the back of the head. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Foot Length

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** From the back of the heel to the tip of the longest toe, standing. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

### Hand Girth

- **Type:** [Length](/docs/measurement/length/length.md)
- **Required:** no
- **Description:** Around the hand over the knuckles, not including the thumb. See [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md).
- **Validation:**
    - Amount > 0 (review: non-standard rule)

## Validation

- All required fields must be present.

## Notes

### References

- [ISO 8559-1](/docs/specifications/iso/iso-8559-1.md)

### Implementation hints

- All languages: each girth and length field's name matches the name of its entry in [iso-8559-1.json](/docs/specifications/iso/iso-8559-1.json), e.g. Waist Girth ↔ "Waist girth". Height and Weight aren't in [iso-8559-1.json](/docs/specifications/iso/iso-8559-1.json).
- All languages: measurements may use different units, e.g. waist in inches and foot length in centimetres. Convert with Length's or Mass's Convert operation before comparing.
- All languages: Height, Weight and the other measurements hold the most recent known values; they aren't a history.
