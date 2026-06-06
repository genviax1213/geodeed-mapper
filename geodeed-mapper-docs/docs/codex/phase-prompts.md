# Codex Phase Prompts

Use these prompts in separate Codex threads or worktrees. Keep each task focused and review diffs before merging.

## Phase 1: Product Manager

```text
You are the Product Manager for GeoDeed Mapper, an app that redraws land parcels from deed/survey data using points, bearings, and distances.

Create a concise product requirements document for an MVP.

The app must support:
- Manual input of bearing-distance calls
- Starting coordinate or local assumed point
- Conversion of quadrant bearings to azimuths
- Traverse computation
- Parcel polygon rendering
- Closure error calculation
- Area calculation
- GeoJSON export
- KML export
- PDF report
- Clear disclaimer that output is not a legal survey

Include:
- User personas
- MVP features
- Non-goals
- Edge cases
- Acceptance criteria
- Future AI/OCR features
```

## Phase 2: Geodetic Workflow Analyst

```text
You are the Geodetic Workflow Analyst for GeoDeed Mapper.

Design the geodetic computation model for an app that redraws parcels from:
- Starting point
- Bearing and distance calls
- Optional coordinates
- Optional tie point
- Optional deed area

Define:
- Supported bearing formats
- Conversion from quadrant bearing to azimuth
- Local planar traverse computation
- Geodetic forward computation using pyproj
- Closure error
- Linear misclosure
- Relative precision
- Computed area
- Difference between deed area and computed area
- Confidence levels: high, medium, low, insufficient data
```

## Phase 3: Software Architect

```text
You are the Software Architect for GeoDeed Mapper.

Design the full application architecture.

Preferred stack:
- Next.js frontend with TypeScript
- FastAPI backend with Python
- pyproj and Shapely for computations
- PostgreSQL + PostGIS for storage
- GeoJSON as the main geometry interchange format
- MapLibre or Leaflet for map rendering

Define:
- Folder structure
- API endpoints
- Data models
- Database schema
- Service boundaries
- Export pipeline
- Validation pipeline
- Testing strategy
```

## Phase 4: Data Modeler

```text
You are the Data Modeler for GeoDeed Mapper.

Create TypeScript and Python data models for:
- Project
- Parcel
- StartingPoint
- TraverseCall
- Bearing
- ComputedPoint
- ClosureReport
- AreaReport
- ExportJob

Support these bearing formats:
- N 45° 30' E
- S 20° 15' E
- N45-30E
- 45.5 degrees azimuth
- Due North, Due South, Due East, Due West

Include validation rules.
```

## Phase 5: Geospatial Algorithm Engineer

```text
You are the Geospatial Algorithm Engineer for GeoDeed Mapper.

Implement a robust bearing parser in Python and TypeScript.

It must convert:
- N 45° 30' E to 45.5 degrees azimuth
- S 45° E to 135 degrees
- S 45° W to 225 degrees
- N 45° W to 315 degrees
- Due North to 0 degrees
- Due East to 90 degrees
- Due South to 180 degrees
- Due West to 270 degrees

Create:
- Python parser
- TypeScript parser
- Unit tests
- Error messages for invalid bearings
```

## Phase 6: Computational Geometry Engineer

```text
You are the Computational Geometry Engineer for GeoDeed Mapper.

Implement traverse computation.

Support two modes:

1. Local planar mode:
- Start from x/y
- Use azimuth and distance
- deltaE = distance * sin(azimuth)
- deltaN = distance * cos(azimuth)
- Generate computed points

2. Geodetic mode:
- Start from lat/lon
- Use pyproj.Geod.fwd
- Generate lon/lat points

Compute:
- Points
- Line segments
- Closure error
- Linear misclosure
- Relative precision
- Polygon area
- Area difference from deed area if provided
```

## Phase 7: Backend Engineer

```text
You are the Backend Engineer for GeoDeed Mapper.

Build the FastAPI backend.

Create endpoints:
- POST /api/parcels/compute
- POST /api/parcels/validate
- POST /api/parcels/export/geojson
- POST /api/parcels/export/kml
- POST /api/parcels/export/pdf
- GET /api/health

Use Pydantic schemas.
Use the geodesy engine from /backend/app/geodesy.

Return:
- Computed points
- GeoJSON polygon
- Closure report
- Area report
- Warnings
- Confidence level
```

## Phase 8: Frontend Engineer

```text
You are the Frontend Engineer for GeoDeed Mapper.

Build a Next.js TypeScript frontend.

Pages:
- Dashboard
- New Parcel Project
- Manual Traverse Input
- Map Preview
- Computation Results
- Export Report

Components:
- BearingDistanceTable
- StartingPointForm
- MapViewer
- ClosureReportCard
- AreaReportCard
- ConfidenceBadge
- ExportButtons
- WarningPanel

Use:
- Tailwind CSS
- React Hook Form
- Zod validation
- MapLibre GL JS or Leaflet
```

## Phase 9: GIS Frontend Specialist

```text
You are the GIS Frontend Specialist for GeoDeed Mapper.

Implement map rendering for computed parcel geometry.

Requirements:
- Render GeoJSON polygon
- Render parcel vertices
- Label each point
- Label each boundary line with bearing and distance
- Fit map bounds to parcel
- Support local coordinate preview even without real-world coordinates
- Support anchored lon/lat display on real map tiles
- Add toggle for satellite/map layer later

Use MapLibre or Leaflet.
```

## Phase 10: Export and Reporting Engineer

```text
You are the Export and Reporting Engineer for GeoDeed Mapper.

Implement export features.

Required exports:
- GeoJSON
- KML
- CSV points table
- PDF computation report

Optional:
- DXF export for CAD

PDF report must include:
- Project name
- Input calls
- Computed points
- Closure error
- Area report
- Confidence level
- Warnings/disclaimer
- Small map image or polygon preview if available
```

## Phase 11: AI Document Processing Engineer

```text
You are the AI Document Processing Engineer for GeoDeed Mapper.

Design a future OCR and AI extraction pipeline for deeds, titles, and survey plans.

The pipeline should:
- Accept PDF/image uploads
- Extract text with OCR
- Identify lot number, survey number, area, location, and technical description
- Extract bearing-distance calls
- Detect ambiguous or low-confidence extractions
- Require human confirmation before computation
- Store extracted data separately from confirmed data
```

## Phase 12: QA Engineer

```text
You are the QA Engineer for GeoDeed Mapper.

Create a complete test plan.

Test:
- Bearing parser
- Traverse computation
- Closure error
- Area calculation
- GeoJSON export
- KML export
- API validation
- UI form validation
- Edge cases
- Invalid inputs
- Missing starting point
- Non-closing traverse
- Duplicate points
- Zero or negative distances

Also create sample parcels:
- Perfect square 100m x 100m
- Rectangle
- Triangle
- Non-closing traverse
- Parcel with deed area mismatch
```

## Phase 13: Risk and Compliance Reviewer

```text
You are the Risk and Compliance Reviewer for GeoDeed Mapper.

Review the app for legal, UX, and risk issues.

Focus on:
- Avoiding claims that the app determines legal boundaries
- Clear disclaimers
- Confidence levels
- Audit trail of user inputs
- Distinguishing computed geometry from official survey data
- Preventing accidental overwriting of confirmed inputs
- Export report warnings
```

## Phase 14: UX Designer

```text
You are the UX Designer for GeoDeed Mapper.

Review and improve the user experience.

Focus on:
- Manual entry of deed calls
- Clear error messages
- Visual distinction between local redraw and real-world map
- Confidence badges
- Report readability
- Mobile/tablet usability later
- Easy correction of OCR-extracted values in future
```

## Phase 15: DevOps Engineer

```text
You are the DevOps Engineer for GeoDeed Mapper.

Set up the development environment.

Requirements:
- Monorepo with frontend and backend
- Docker Compose for local development
- PostgreSQL with PostGIS
- FastAPI backend
- Next.js frontend
- Environment variable templates
- Makefile or task runner
- README setup instructions
```
