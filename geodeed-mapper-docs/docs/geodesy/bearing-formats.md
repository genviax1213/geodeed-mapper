# Bearing Formats

## Supported Inputs

The app should support the following bearing formats:

```text
N 45° 30' E
N 45 30 E
N45-30E
S 20° 15' E
S 45 W
N 45 W
Due North
Due East
Due South
Due West
45.5 degrees azimuth
```

## Quadrant Bearing Conversion

| Input | Azimuth |
|---|---:|
| N θ E | θ |
| S θ E | 180 - θ |
| S θ W | 180 + θ |
| N θ W | 360 - θ |

## Cardinal Directions

| Input | Azimuth |
|---|---:|
| North / Due North / N | 0° |
| East / Due East / E | 90° |
| South / Due South / S | 180° |
| West / Due West / W | 270° |

## Examples

```text
N 45 E       => 45
N 45 30 E    => 45.5
S 45 E       => 135
S 45 W       => 225
N 45 W       => 315
Due East     => 90
```

## Validation Rules

- Degrees must be between 0 and 90 for quadrant bearings.
- Minutes must be between 0 and 59.
- Seconds must be between 0 and 59 if supported.
- Azimuth must be greater than or equal to 0 and less than 360.
- Empty, ambiguous, or malformed bearings should return clear validation errors.
