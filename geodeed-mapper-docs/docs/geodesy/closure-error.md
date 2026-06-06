# Closure Error

## Definition

Closure error is the distance between the computed final point of a traverse and the starting point.

A perfectly closed traverse has zero closure error.

## Local Closure Error

```text
dx = final_x - start_x
dy = final_y - start_y
closure_error = sqrt(dx^2 + dy^2)
```

## Traverse Length

```text
total_traverse_length = sum(all line distances)
```

## Relative Precision

```text
relative_precision = total_traverse_length / closure_error
```

Represented as:

```text
1:N
```

Example:

```text
closure_error = 0.40 m
total_length = 1000 m
relative_precision = 1000 / 0.40 = 2500
result = 1:2500
```

## Closure Status Labels

Suggested status labels:

| Status | Meaning |
|---|---|
| closed | Closure error is zero or near zero |
| acceptable_with_review | Closure error exists but may be tolerable for preliminary visualization |
| high_error | Closure error may indicate input mistake or document inconsistency |
| invalid | Computation cannot be completed |

## Warning Text

```text
The computed traverse does not close exactly. Review the input bearings and distances before relying on this redraw.
```
