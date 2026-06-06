# Risk Review

## Main Risks

### Legal Misinterpretation

Users may treat the computed redraw as an official boundary. The app must repeatedly clarify that the output is preliminary unless professionally verified.

### Incorrect Input Data

Deeds, titles, and old survey plans may contain missing, outdated, or inconsistent information.

Mitigation:

- Show original input values.
- Report parsing assumptions.
- Warn about closure error.
- Require human confirmation for AI-extracted data.

### Datum and CRS Errors

A parcel may appear in the wrong location if the wrong coordinate reference system is assumed.

Mitigation:

- Require CRS field for anchored mode when possible.
- Show datum/CRS assumptions in reports.
- Provide confidence levels.

### Overreliance on AI Extraction

Future OCR/AI extraction may misread bearings or distances.

Mitigation:

- AI extraction must produce draft data only.
- User must review and confirm extracted calls.
- Preserve original extracted text and confirmed edited values separately.

## Product Safety Rules

1. Never claim legal certainty.
2. Never hide closure error.
3. Never auto-correct deed data without showing the correction.
4. Always label unanchored drawings clearly.
5. Always include disclaimer in exported reports.
