# User Stories

## Manual Parcel Redraw

As a user, I want to enter a starting point and bearing-distance calls so that I can redraw the shape of a parcel from a deed or survey plan.

Acceptance criteria:

- User can enter a starting point.
- User can add, edit, reorder, and remove traverse calls.
- User can compute the resulting points.
- User can view the parcel polygon.

## Closure Review

As a user, I want to see closure error so that I can understand whether the input calls form a reliable closed parcel.

Acceptance criteria:

- App displays closure distance.
- App displays relative precision where possible.
- App warns if closure error is high.

## Area Comparison

As a user, I want to compare computed area against deed area so that I can detect possible input or document inconsistencies.

Acceptance criteria:

- User can enter deed area.
- App displays computed area.
- App displays area difference in square meters and percent.

## Export Report

As a user, I want to export a computation report so that I can share preliminary findings with a client or technical reviewer.

Acceptance criteria:

- PDF includes input calls.
- PDF includes computed points.
- PDF includes closure and area reports.
- PDF includes warnings and disclaimer.

## Local Redraw Mode

As a user, I want to redraw a parcel even without real-world coordinates so that I can inspect the shape from technical descriptions.

Acceptance criteria:

- App supports assumed local starting point.
- App clearly labels the output as unanchored.

## Anchored Coordinate Mode

As a user, I want to place the parcel on a real map when I have a known lat/lon or projected coordinate.

Acceptance criteria:

- User can enter a real-world starting coordinate.
- App can compute geodetic forward positions.
- App shows parcel on map tiles.
