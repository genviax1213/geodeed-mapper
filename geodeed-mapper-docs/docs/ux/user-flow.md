# UX User Flow

## Main Flow

```text
Create Project
  ↓
Choose Mode
  - Local redraw only
  - Anchored map location
  ↓
Enter Starting Point
  ↓
Enter Bearing-Distance Calls
  ↓
Compute Parcel
  ↓
View Redraw / Map Preview
  ↓
Review Closure, Area, Confidence
  ↓
Export Report or Geometry
```

## Recommended Buttons

```text
Create Project
Compute Parcel
Check Closure
Preview Redraw
Export GeoJSON
Export KML
Export CSV
Generate PDF Report
```

## Avoid These Button Labels

```text
Locate Official Boundary
Verify Legal Lot
Certify Survey
```

## UI Components

- BearingDistanceTable
- StartingPointForm
- MapViewer
- ClosureReportCard
- AreaReportCard
- ConfidenceBadge
- ExportButtons
- WarningPanel

## Local Mode UX

Local mode should not show a real-world basemap by default. It should use a simple canvas or coordinate grid.

Message:

```text
This is a local redraw. It shows parcel shape only, not verified real-world location.
```

## Anchored Mode UX

Anchored mode may show a map baselayer when a known coordinate is supplied.

Message:

```text
This preview uses the supplied coordinate anchor and computation assumptions. Verify against official survey data before legal use.
```
