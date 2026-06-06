# Test Plan

## Objectives

Ensure GeoDeed Mapper computes parcel redraws reliably, validates input clearly, and avoids misleading output.

## Backend Unit Tests

### Bearing Parser

Test cases:

```text
N 45 E       => 45
N 45 30 E    => 45.5
S 45 E       => 135
S 45 W       => 225
N 45 W       => 315
Due North    => 0
Due East     => 90
Due South    => 180
Due West     => 270
```

Invalid cases:

```text
N 100 E
S -10 W
ABC
N E 45
empty string
```

### Traverse Computation

Fixtures:

1. Perfect 100m x 100m square
2. Rectangle
3. Triangle
4. Non-closing traverse
5. Parcel with deed area mismatch
6. Invalid bearing formats
7. Missing starting point
8. Negative distance

### Square Fixture

```text
Start: 0,0
Line 1: Due East, 100
Line 2: Due South, 100
Line 3: Due West, 100
Line 4: Due North, 100
Expected area: 10,000 sqm
Expected closure error: 0
```

### Closure Tests

- Perfect closure returns zero error.
- Non-closing traverse returns computed error distance.
- Relative precision is computed when closure error is not zero.

### Area Tests

- Square area equals 10,000 sqm.
- Rectangle area equals width × height.
- Area mismatch returns difference and percent difference.

## API Tests

- POST /api/parcels/compute accepts valid input.
- Invalid bearing returns 422 or structured validation error.
- Negative distance returns validation error.
- Missing starting point returns validation error.
- Response includes points, closure, area, confidence, and warnings.

## Frontend Tests

- Bearing-distance rows can be added and removed.
- Required fields show validation messages.
- Compute button is disabled for invalid input.
- Results panel displays closure and area.
- Export buttons are visible only after successful computation.

## Export Tests

- GeoJSON output is valid Feature or FeatureCollection.
- KML output is valid XML.
- CSV includes point sequence and coordinates.
- PDF includes disclaimer.
