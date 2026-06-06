# API Contract

## Base Path

```text
/api
```

## Health Check

```http
GET /api/health
```

Response:

```json
{
  "status": "ok"
}
```

## Compute Parcel

```http
POST /api/parcels/compute
```

Request:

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
    }
  ],
  "deedAreaSqm": 10000
}
```

Response:

```json
{
  "points": [
    { "id": 1, "x": 0, "y": 0 },
    { "id": 2, "x": 85.21, "y": 85.21 }
  ],
  "geojson": {
    "type": "Feature",
    "geometry": {
      "type": "Polygon",
      "coordinates": []
    },
    "properties": {}
  },
  "closure": {
    "errorDistance": 0.42,
    "relativePrecision": "1:2500",
    "status": "acceptable_with_review"
  },
  "area": {
    "computedSqm": 10023.4,
    "deedSqm": 10000,
    "differenceSqm": 23.4,
    "differencePercent": 0.234
  },
  "confidence": "medium",
  "warnings": [
    "Parcel was computed from supplied calls only.",
    "No official control point was provided."
  ]
}
```

## Validate Parcel

```http
POST /api/parcels/validate
```

Purpose:

Validate input without generating final exports.

## Export GeoJSON

```http
POST /api/parcels/export/geojson
```

Returns:

- GeoJSON file or JSON response

## Export KML

```http
POST /api/parcels/export/kml
```

Returns:

- KML file

## Export CSV

```http
POST /api/parcels/export/csv
```

Returns:

- CSV file containing computed points and line data

## Export PDF

```http
POST /api/parcels/export/pdf
```

Returns:

- PDF report with computation details, warnings, and disclaimer
