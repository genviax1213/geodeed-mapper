# System Architecture

## Overview

GeoDeed Mapper uses a frontend for data entry and visualization, a backend for computation and exports, and a geospatial database for project storage.

```text
Frontend
  | Manual input, map preview, reports
  v
Backend API
  | Validation, traverse computation, exports
  v
Geodetic Engine
  | pyproj, Shapely
  v
Database
  | PostgreSQL + PostGIS
```

## Recommended Stack

```text
Frontend: Next.js, React, TypeScript, Tailwind CSS
Backend: FastAPI, Python
Computation: pyproj, Shapely
Database: PostgreSQL + PostGIS
Map display: MapLibre GL JS or Leaflet
Exports: GeoJSON, KML, CSV, PDF
```

## Major Modules

### Frontend

- Project dashboard
- New parcel form
- Bearing-distance table
- Starting point form
- Map or local canvas preview
- Closure report panel
- Area report panel
- Confidence badge
- Export controls

### Backend

- API routing
- Pydantic validation
- Bearing parsing
- Traverse computation
- Closure calculation
- Area calculation
- Confidence scoring
- Export generation

### Geodetic Engine

The geodetic engine should be isolated from API and UI logic. It should expose pure functions where possible.

Core functions:

- parse_bearing
- compute_local_traverse
- compute_geodetic_traverse
- compute_closure
- compute_area
- build_geojson

### Database

The database stores projects, parcels, input calls, computed points, reports, and export metadata.

## Computation Modes

### Local Redraw Mode

Uses assumed local coordinates, such as X=0, Y=0. This mode is useful for redrawing the shape only.

### Anchored Coordinate Mode

Uses a known coordinate and coordinate reference system. This mode is used when the parcel can be placed on a real-world map.

## Risk Boundary

Any output generated from user-supplied data must be labeled as computed and preliminary unless verified by official control data or a licensed geodetic engineer.
