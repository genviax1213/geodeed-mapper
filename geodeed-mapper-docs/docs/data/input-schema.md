# Input Schema

## Parcel Compute Request

```json
{
  "projectName": "Sample Lot",
  "mode": "local",
  "startingPoint": {
    "x": 0,
    "y": 0
  },
  "calls": [
    {
      "label": "Line 1",
      "bearing": "N 45° 30' E",
      "distance": 120.5,
      "distanceUnit": "m"
    },
    {
      "label": "Line 2",
      "bearing": "S 20° 15' E",
      "distance": 80.25,
      "distanceUnit": "m"
    }
  ],
  "deedAreaSqm": 10000
}
```

## Required Fields

| Field | Required | Notes |
|---|---|---|
| projectName | yes | Human-readable project name |
| mode | yes | local or anchored |
| startingPoint | yes | x/y for local, lon/lat for anchored |
| calls | yes | One or more traverse calls |
| bearing | yes | Bearing or azimuth text |
| distance | yes | Positive numeric distance |
| distanceUnit | yes | MVP should support meters first |
| deedAreaSqm | no | Optional area from deed/title |

## Validation Rules

- Distance must be positive.
- At least one call is required.
- Starting point must match computation mode.
- Bearing must parse into a valid azimuth.
- Anchored mode requires longitude and latitude.
- Local mode requires x and y.
