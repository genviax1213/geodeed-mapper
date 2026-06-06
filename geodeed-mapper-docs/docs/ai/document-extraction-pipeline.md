# AI Document Extraction Pipeline

## Purpose

Future versions of GeoDeed Mapper may allow users to upload deed, title, or survey plan documents and extract candidate parcel data automatically.

## Important Rule

AI extraction must not directly produce final geometry. Extracted values must be reviewed and confirmed by the user before computation.

## Pipeline

```text
Upload PDF or image
  ↓
OCR extraction
  ↓
AI document parsing
  ↓
Candidate fields and boundary calls
  ↓
Confidence scoring per extracted value
  ↓
Human review and correction
  ↓
Confirmed input data
  ↓
Traverse computation
```

## Extracted Fields

- Lot number
- Survey number
- Title number
- Tax declaration number
- Barangay / municipality / province
- Area
- Boundary owners
- Technical description
- Bearing-distance calls
- Tie point
- Coordinate references
- Plan number

## Data Separation

Store AI-extracted data separately from user-confirmed data.

Suggested states:

```text
extracted_unconfirmed
user_confirmed
computed
exported
```

## Warnings

If extraction confidence is low, the app should show:

```text
Some values were extracted with low confidence. Please review the original document and correct the values before computing the parcel.
```
