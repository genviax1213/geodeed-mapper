# Codex Master Handoff

## Project

GeoDeed Mapper

## Build Objective

Build a geodetic parcel redraw app that converts deed, title, or survey boundary calls into a computed parcel drawing.

The app lets users enter a starting point and a sequence of bearing-distance calls. It computes parcel vertices, redraws the parcel as a polygon, calculates closure error and area, displays the parcel on a map or local canvas, and exports GeoJSON, KML, CSV, and PDF reports.

## Important Boundary

The app is for visualization, preliminary review, and computation from supplied data. It must not claim to determine official legal boundaries. All reports and UI warnings must clearly state that verification by a licensed geodetic engineer or official land authority is required for legal use.

## Preferred Stack

```text
Monorepo
Frontend: Next.js, React, TypeScript, Tailwind CSS
Backend: FastAPI, Python
Geodetic computation: pyproj and Shapely
Database: PostgreSQL with PostGIS
Map display: MapLibre GL JS or Leaflet
Main interchange format: GeoJSON
```

## MVP Features

1. Create parcel project
2. Choose computation mode:
   - Local redraw mode using x/y coordinates
   - Anchored mode using lat/lon coordinates
3. Enter starting point
4. Enter bearing-distance calls
5. Parse quadrant bearings and azimuth bearings
6. Compute traverse points
7. Draw parcel polygon
8. Calculate closure error
9. Calculate area
10. Compare computed area with deed area if supplied
11. Assign confidence level
12. Export GeoJSON
13. Export KML
14. Export CSV point table
15. Generate PDF report
16. Show warnings and disclaimers

## Supported Bearing Examples

```text
N 45° 30' E
N 45 30 E
S 20° 15' E
S 45 W
N 45 W
Due North
Due East
Due South
Due West
45.5 degrees azimuth
```

## Bearing Conversion

```text
N θ E = θ
S θ E = 180 - θ
S θ W = 180 + θ
N θ W = 360 - θ
```

## Local Traverse Formula

```text
azimuth_rad = azimuth_deg * pi / 180

delta_easting = distance * sin(azimuth_rad)
delta_northing = distance * cos(azimuth_rad)

next_x = current_x + delta_easting
next_y = current_y + delta_northing
```

## Required Backend Files

```text
backend/app/main.py
backend/app/api/parcels.py
backend/app/models/schemas.py
backend/app/services/parcel_service.py
backend/app/geodesy/bearing.py
backend/app/geodesy/traverse.py
backend/app/geodesy/closure.py
backend/app/geodesy/area.py
backend/app/exports/geojson_export.py
backend/app/exports/kml_export.py
backend/app/exports/csv_export.py
backend/app/exports/pdf_export.py
```

## Required Frontend Files

```text
frontend/src/app/page.tsx
frontend/src/app/projects/new/page.tsx
frontend/src/components/BearingDistanceTable.tsx
frontend/src/components/StartingPointForm.tsx
frontend/src/components/MapViewer.tsx
frontend/src/components/ParcelLayer.tsx
frontend/src/components/ClosureReportCard.tsx
frontend/src/components/AreaReportCard.tsx
frontend/src/components/ConfidenceBadge.tsx
frontend/src/components/ExportButtons.tsx
frontend/src/components/WarningPanel.tsx
frontend/src/lib/api.ts
frontend/src/lib/geodesy/bearing.ts
frontend/src/lib/map/geojson.ts
frontend/src/types/geodetic.ts
```

## Required Docs

```text
docs/product/PRD.md
docs/architecture/system-architecture.md
docs/architecture/api-contract.md
docs/geodesy/bearing-formats.md
docs/geodesy/traverse-computation.md
docs/geodesy/closure-error.md
docs/geodesy/confidence-levels.md
docs/testing/test-plan.md
docs/risk/disclaimer-text.md
```

## Required Tests

- Bearing parser tests
- Traverse computation tests
- Closure error tests
- Area tests
- Export tests
- API tests

## Test Fixtures

1. Perfect 100m x 100m square
2. Rectangle
3. Triangle
4. Non-closing traverse
5. Parcel with deed area mismatch
6. Invalid bearing formats
7. Missing starting point
8. Negative distance

## Confidence Levels

### High

Anchored to known coordinates or official control data.

### Medium

Complete bearing-distance calls and starting point but limited verification.

### Low

Complete shape but no reliable real-world anchor.

### Insufficient

Missing or unusable data.

## PDF Report Must Include

- Project name
- Input calls
- Computed points
- Closure error
- Area report
- Confidence level
- Warnings
- Disclaimer

## Required Disclaimer

```text
This report was generated from user-supplied deed or survey data. The computed parcel drawing is for reference, visualization, and preliminary review only. It is not a substitute for verification by a licensed geodetic engineer or the appropriate land authority.
```

## Development Rules

- Keep computation logic isolated and well-tested.
- Do not mix UI code with geodetic formulas.
- Do not add OCR until manual input, computation, map rendering, and export are working.
- Make small commits per feature.
- Update tests whenever computation logic changes.
- Do not overclaim legal accuracy in UI or reports.

## First Codex Task

```text
Create the initial monorepo for GeoDeed Mapper using Next.js frontend and FastAPI backend. Add Docker Compose with PostgreSQL/PostGIS. Add README, .env.example, basic health endpoint, frontend landing page, and project folder structure. Do not implement geodetic computation yet. Keep the first commit focused on project setup.
```

## Second Codex Task

```text
Implement the bearing parser and local traverse computation engine with unit tests before building the UI.
```
