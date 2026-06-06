# GeoDeed Mapper Documentation Pack

GeoDeed Mapper is a proposed geodetic parcel redraw app that converts deed, title, or survey boundary calls into a computed parcel drawing.

The app is intended for visualization, preliminary review, and computation from supplied data. It must not claim to determine official legal boundaries. Legal or official boundary work must be verified by a licensed geodetic engineer or the appropriate land authority.

## Documentation Index

- [Product Requirements](docs/product/PRD.md)
- [User Stories](docs/product/user-stories.md)
- [MVP Scope](docs/product/mvp-scope.md)
- [System Architecture](docs/architecture/system-architecture.md)
- [API Contract](docs/architecture/api-contract.md)
- [Database Schema](docs/architecture/database-schema.md)
- [Folder Structure](docs/architecture/folder-structure.md)
- [Bearing Formats](docs/geodesy/bearing-formats.md)
- [Traverse Computation](docs/geodesy/traverse-computation.md)
- [Closure Error](docs/geodesy/closure-error.md)
- [Confidence Levels](docs/geodesy/confidence-levels.md)
- [Input Schema](docs/data/input-schema.md)
- [Testing Plan](docs/testing/test-plan.md)
- [Disclaimer Text](docs/risk/disclaimer-text.md)
- [Risk Review](docs/risk/risk-review.md)
- [UX User Flow](docs/ux/user-flow.md)
- [AI Document Extraction Pipeline](docs/ai/document-extraction-pipeline.md)
- [Codex Master Handoff](docs/codex/final-handoff.md)
- [Codex Phase Prompts](docs/codex/phase-prompts.md)

## Recommended Build Order

1. Project skeleton and Docker setup
2. Bearing parser
3. Local traverse computation
4. Closure and area computation
5. Backend API
6. Frontend manual input UI
7. Map preview
8. GeoJSON, KML, CSV, and PDF exports
9. Project save/load
10. Anchored coordinate mode
11. AI/OCR document extraction

## Recommended Stack

```text
Frontend: Next.js, React, TypeScript, Tailwind CSS
Backend: FastAPI, Python
Geodetic computation: pyproj, Shapely
Database: PostgreSQL + PostGIS
Map display: MapLibre GL JS or Leaflet
Primary geometry format: GeoJSON
```
