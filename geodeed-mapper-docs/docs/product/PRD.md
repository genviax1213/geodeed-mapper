# Product Requirements Document

## Product Name

GeoDeed Mapper

## Product Goal

GeoDeed Mapper helps users redraw land parcels from deed, title, or survey boundary descriptions using starting points, bearings, and distances.

The system computes parcel vertices, draws the parcel polygon, calculates closure error and area, displays the result on a map or local canvas, and exports computation reports.

## Target Users

### Property Due Diligence User

A buyer, seller, broker, or landowner who wants a preliminary visualization of a parcel based on deed or survey data.

### Technical Assistant / Drafting User

A CAD, GIS, or survey support worker who wants to quickly convert bearing-distance calls into a polygon for review.

### Geodetic Professional Support User

A licensed geodetic engineer or assistant who wants a computation and visualization aid, not a replacement for professional survey judgment.

## MVP Features

1. Create parcel project
2. Choose computation mode:
   - Local redraw mode
   - Anchored coordinate mode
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

## Non-Goals for MVP

- Automatic OCR from deed images
- Automatic title verification
- Official cadastral lookup
- Legal boundary certification
- Full CAD drafting suite
- Boundary dispute resolution
- Automatic correction of defective deed descriptions

## Future Features

- OCR upload for deeds, titles, and survey plans
- AI-assisted extraction of technical descriptions
- Human confirmation screen for extracted calls
- DXF export
- Shapefile export
- Parcel comparison against cadastral datasets
- Multi-parcel project management
- Team collaboration
- Audit log

## Core Product Boundary

GeoDeed Mapper can compute and redraw a parcel from supplied data. It must not claim to determine an official or legal land boundary.

## Acceptance Criteria

The MVP is acceptable when a user can:

1. Enter a starting coordinate.
2. Enter a sequence of bearings and distances.
3. Compute parcel vertices.
4. See a parcel drawing.
5. View closure error and computed area.
6. Export GeoJSON, KML, CSV, and PDF.
7. See clear warnings when data is incomplete or unanchored.
