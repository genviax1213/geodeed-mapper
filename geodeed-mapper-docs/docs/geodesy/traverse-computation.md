# Traverse Computation

## Definition

A traverse is a sequence of connected boundary lines. Each line is described by bearing or azimuth and distance.

## Local Planar Mode

Local mode computes points in an assumed coordinate plane. It is useful when the user wants to redraw the parcel shape but does not have a real-world coordinate anchor.

Formula:

```text
azimuth_rad = azimuth_deg * pi / 180

delta_easting = distance * sin(azimuth_rad)
delta_northing = distance * cos(azimuth_rad)

next_x = current_x + delta_easting
next_y = current_y + delta_northing
```

## Geodetic Mode

Geodetic mode uses an Earth ellipsoid and a known coordinate, typically latitude and longitude.

Recommended library:

```text
pyproj.Geod.fwd(lon, lat, azimuth, distance)
```

This computes the destination coordinate from a starting longitude/latitude, azimuth, and distance.

## Required Inputs

### Local Mode

- Starting x
- Starting y
- Bearing or azimuth per line
- Distance per line

### Anchored Geodetic Mode

- Starting longitude
- Starting latitude
- Bearing or azimuth per line
- Distance per line
- Ellipsoid or CRS assumption

## Output Points

Each traverse computation should produce:

- Point ID
- Sequence number
- x/y for local mode
- lon/lat for geodetic mode, if available
- Source line label

## Polygon Closure

If the last point is not equal to the first point, the traverse has a closure error. The app may display the polygon as supplied, but it should report the closure error clearly.
