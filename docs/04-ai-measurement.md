# AI And Measurement Context

## Goal

Define how the product turns construction plan PDFs into reviewable roofing measurements.

This document covers:

- PDF parsing.
- Page rendering.
- OCR and sheet understanding.
- Scale detection and calibration.
- Computer vision requirements.
- Geometry normalization.
- Measurement calculations.
- Confidence scoring.
- Human correction feedback.

The system should produce a useful first-pass takeoff, not an unreviewable black-box answer.

## AI Product Contract

The AI system must return measurement candidates that a roofer can inspect, correct, approve, and export.

It should not return only a final number.

For every detected measurement, the system should know:

- Which sheet it came from.
- Which plan-space geometry produced it.
- What type of roofing element it represents.
- What confidence the system has.
- Which scale was used.
- Whether a human confirmed or changed it.

## Processing Pipeline

High-level pipeline:

1. Store original PDF.
2. Extract PDF metadata.
3. Split PDF into pages.
4. Render each page to image tiles and preview thumbnails.
5. Extract embedded text and vector linework when available.
6. Run OCR when embedded text is missing or poor.
7. Classify sheets and recommend roofing-relevant pages.
8. Detect or request scale calibration.
9. Detect roofing geometry and objects.
10. Normalize detections into plan coordinates.
11. Calculate areas, lengths, counts, and derived quantities.
12. Score confidence and create review flags.
13. Persist measurements as editable geometry.
14. Render overlays in the plan viewer.
15. Recalculate live after user edits.

## PDF Parsing Requirements

The PDF ingestion layer should preserve the original file and create derived assets.

Required derived assets:

- Page records.
- Page thumbnails.
- Full-resolution page renderings.
- Optional high-resolution tiles for zoom.
- Extracted text.
- Extracted vector drawing primitives where available.
- Page dimensions.
- Rotation.
- Source file metadata.

PDFs may be:

- Vector-native plan sheets.
- Scanned image PDFs.
- Mixed vector and raster PDFs.
- Rotated.
- Password protected.
- Flattened.
- Large multi-page plan sets.
- Revised addenda files in future versions.

## Page Coordinate Systems

The system must consistently translate between:

- PDF points.
- Rendered image pixels.
- Viewer canvas coordinates.
- Plan-space coordinates.
- Real-world units.

All stored geometry should use a normalized sheet coordinate system so measurements remain stable across different render resolutions.

Recommended normalized coordinate model:

- Store coordinates in PDF/page coordinate space or normalized 0-1 page coordinates.
- Store render metadata separately.
- Calculate real-world quantities from geometry plus sheet scale.

Avoid storing only screen pixels as the source of truth.

## Sheet Classification

The system should classify sheets before measurement processing.

Candidate sheet classes:

- Roof plan.
- Floor plan.
- Elevation.
- Section.
- Detail.
- Specification.
- Cover/index.
- Site plan.
- Mechanical/electrical/plumbing.
- Unknown.

Roofing MVP should prioritize:

- Roof plans.
- Enlarged roof plans.
- Relevant elevations.
- Roofing details as reference-only.

Classification signals:

- Sheet title text.
- Sheet number.
- Title block.
- OCR keywords.
- Drawing layout.
- Symbols.
- Repeated geometric patterns.
- User corrections.

## Scale Detection

Scale is a critical trust point. The system should never silently calculate quantities from uncertain scale.

Scale detection inputs:

- Title block scale labels.
- Graphic scale bars.
- Known dimensions.
- Page size and drawing conventions.
- User calibration.

Scale statuses:

- Not detected.
- Detected, needs confirmation.
- Confirmed.
- Manually calibrated.
- Inconsistent.
- Not applicable.

The system should store scale per sheet.

## Manual Calibration

Manual scale calibration should be fast and obvious.

Workflow:

1. User selects calibration mode.
2. User draws a line over a known dimension.
3. User enters the real-world length.
4. System calculates scale.
5. System previews the result.
6. User confirms.

Calibration data to store:

- Calibration line coordinates.
- Entered real-world value.
- Unit.
- Calculated pixel-to-unit ratio.
- User ID.
- Timestamp.

## Computer Vision Requirements

### Roofing MVP Detection Targets

The model should attempt to detect:

- Roof planes.
- Eaves/perimeter.
- Ridges.
- Hips.
- Valleys.
- Parapets where visually identifiable.
- Penetrations.
- Drains.
- Curbs.
- Skylights.
- Equipment pads.
- Roof hatches.
- Notes and labels relevant to roofing scope.

### Future Detection Targets

Future modules may require:

- Rooms and floor zones.
- Walls.
- Ceilings.
- Doors.
- Windows.
- Trim.
- Siding elevations.
- Corners.
- Gables.
- Drywall openings.

The detection system should use shared geometry primitives wherever possible.

## Geometry Primitives

Core primitives:

- Point.
- LineString.
- Polygon.
- MultiPolygon.
- Rectangle.
- Circle/ellipse approximation.
- Annotation label.

Roofing element mapping:

- Roof plane: polygon.
- Eave/perimeter: line or boundary segment.
- Ridge: line.
- Hip: line.
- Valley: line.
- Penetration: point or small polygon.
- Drain: point.
- Curb/skylight/equipment: polygon or rectangle.

## Measurement Types

Base measurements:

- Area.
- Length.
- Count.
- Perimeter.
- Slope-adjusted area.

Derived roofing quantities:

- Roof squares.
- Waste-adjusted squares.
- Ridge length.
- Hip length.
- Valley length.
- Eave length.
- Penetration count.
- Drain count.
- Curb count.
- Skylight count.

Future derived quantities:

- Starter.
- Drip edge.
- Underlayment rolls.
- Membrane rolls.
- Fasteners.
- Insulation boards.
- Flashing.
- Coping.

## Measurement Engine

The measurement engine should be deterministic.

AI proposes geometry. The measurement engine calculates quantities from that geometry.

This separation matters because:

- Quantities must be reproducible.
- User edits must recalculate instantly.
- Exports must trace back to approved geometry.
- Testing is easier when calculation logic is deterministic.

## Area Calculation

For roof planes:

1. Convert stored sheet geometry into real-world coordinates using scale.
2. Calculate planar area.
3. Apply slope adjustment if pitch is known.
4. Apply waste assumption if selected.
5. Convert to squares.

Roofing square formula:

- `squares = square_feet / 100`

Slope adjustment should support:

- No pitch.
- Project-level pitch.
- Sheet-level pitch.
- Plane-level pitch.

Plane-level pitch is most accurate but may be too much for MVP. MVP may start with project-level or manual plane-level pitch only when needed.

## Length Calculation

For linear measurements:

1. Convert line geometry into real-world units using scale.
2. Sum segments by classification.
3. Round using project assumptions.
4. Show both raw and rounded values where useful.

Line categories:

- Eave/perimeter.
- Ridge.
- Hip.
- Valley.
- Parapet.
- Custom line item.

## Count Calculation

For objects:

1. Count object markers or polygons by type.
2. Associate objects with source sheet.
3. Optionally associate objects with containing roof plane.
4. Show user-added and AI-detected counts separately if useful.

Object categories:

- Drain.
- Penetration.
- Curb.
- Skylight.
- Equipment.
- Hatch.
- Other.

## Confidence Scoring

Confidence should drive review, not hide uncertainty.

Inputs to confidence:

- Model detection confidence.
- Geometry quality.
- Whether polygon is closed.
- Whether scale is confirmed.
- Whether dimensions conflict.
- Whether object overlaps expected plan region.
- Whether similar elements are detected consistently.
- Whether sheet classification is confident.

Confidence bands:

- High.
- Medium.
- Low.
- Needs user action.

Low-confidence items should be reviewable as a queue.

## Review Flags

Potential flags:

- Scale is missing.
- Scale was auto-detected but not confirmed.
- Roof plane confidence is low.
- Polygon is not closed.
- Polygon is unusually small.
- Polygon overlaps another roof plane.
- Possible duplicate line.
- Line type is uncertain.
- Object type is uncertain.
- Sheet has roof-like geometry but was excluded.
- Sheet was selected but no roof geometry was detected.

Every flag should include a recommended action.

## Human Corrections As Data

User corrections are valuable, but the product should treat them carefully.

Track:

- Original AI geometry.
- Final human-approved geometry.
- Edit type.
- User ID.
- Timestamp.
- Project and sheet context.

Potential future use:

- Model evaluation.
- Fine-tuning datasets.
- Rule improvements.
- Workflow analytics.

Privacy principle:

- Do not use customer plan data for model training without explicit permission.

## AI Architecture Options

### MVP Approach

Use a hybrid approach:

- Deterministic PDF parsing for text, page metadata, rendering, and vector extraction.
- Vision model for sheet classification, label understanding, and uncertain plan interpretation.
- Classical geometry processing for lines, polygons, cleanup, and measurement calculations.
- Human review for final approval.

This avoids betting everything on one model.

### Later Approach

Add specialized models when enough labeled data exists:

- Roof plane segmentation.
- Line classification.
- Symbol/object detection.
- Sheet classifier.
- Scale detector.

Specialized models may improve cost, latency, and consistency once the product has real training data.

## Evaluation Requirements

The AI system should be evaluated on real plan sets.

Metrics:

- Sheet recommendation precision and recall.
- Scale detection accuracy.
- Roof plane detection recall.
- Roof area error percentage.
- Linear measurement error percentage.
- Object count precision and recall.
- Human correction rate.
- Time saved versus manual takeoff.
- Export acceptance rate.

Useful internal benchmark:

- Collect a set of manually verified roofing plan takeoffs.
- Run every pipeline change against the benchmark.
- Track deltas over time.

## Accuracy Targets

Early private alpha:

- Useful first-pass output on at least 50% of selected real roofing plan sets.
- Human correction workflow faster than manual tracing for successful plan sets.
- Clear failure modes when output is not useful.

Paid beta target:

- Useful first-pass output on at least 75% of supported roofing plan sets.
- Roof area within an acceptable review band before correction.
- Scale uncertainty always surfaced.

Production target:

- The product consistently saves time because review plus correction is faster than manual tracing.

The exact numeric accuracy targets should be set after collecting real baseline data from roofing estimators.

## Failure Handling

The system should fail transparently.

Failure examples:

- PDF unreadable.
- Page render failed.
- No roofing sheets found.
- Scale not detected.
- Geometry detection uncertain.
- Processing timed out.

Good failure behavior:

- Explain the issue.
- Preserve uploaded files.
- Allow manual scale or manual measurement.
- Let the user retry processing.
- Ask for user confirmation instead of guessing silently.

## Technical Libraries To Evaluate

Candidate PDF/rendering:

- PyMuPDF for PDF extraction, rendering, text, annotations, and drawings.

Candidate geometry:

- Shapely for polygon and line calculations.
- PostGIS for persisted spatial queries and geometry storage.

Candidate image/CV:

- OpenCV for image preprocessing and line detection.
- Vision-language models for semantic interpretation.
- Later: specialized segmentation/object-detection models.

## References

- PyMuPDF docs: https://pymupdf.readthedocs.io/en/latest/
- Shapely docs: https://shapely.readthedocs.io/en/stable/manual.html
- PostGIS docs: https://postgis.net/documentation/
- OpenAI vision docs: https://developers.openai.com/api/docs/guides/images-vision

