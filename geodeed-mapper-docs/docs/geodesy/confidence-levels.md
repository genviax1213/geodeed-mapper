# Confidence Levels

## Purpose

Confidence levels communicate the reliability of the computed parcel drawing based on input completeness and geodetic anchoring.

## High Confidence

Use when:

- Parcel is anchored to known coordinates or official survey control data.
- Bearing-distance calls are complete.
- Closure error is acceptable.
- Coordinate reference system or datum is known.

Label:

```text
High confidence: Computed from complete calls and known coordinate/control data.
```

## Medium Confidence

Use when:

- Bearing-distance calls are complete.
- Starting point is known or reasonably defined.
- Some external verification is missing.

Label:

```text
Medium confidence: Complete computation, but limited external verification.
```

## Low Confidence

Use when:

- Parcel shape can be redrawn.
- No reliable real-world anchor is available.
- Output is useful mainly for shape review.

Label:

```text
Low confidence: Parcel shape was computed, but real-world location is not verified.
```

## Insufficient Data

Use when:

- Missing bearings.
- Missing distances.
- Missing starting point.
- Contradictory or unreadable calls.
- Computation cannot form a usable polygon.

Label:

```text
Insufficient data: The supplied information is not enough to compute a reliable parcel drawing.
```
