# Workflow Context

## Workflow Goal

Define the current and future workflows for an AI-assisted, human-verified roofing takeoff product. This document should guide user stories, functional requirements, wireframes, and acceptance criteria.

The core workflow should help an estimator move from plan PDF to reviewed quantities without forcing a full estimating-system migration.

## Current Roofing Estimator Workflow

Typical current workflow:

1. Receive bid invitation, plan set, addenda, and project details by email, portal, or general contractor platform.
2. Download plan PDFs and related documents.
3. Open plans in Bluebeam, PlanSwift, STACK, or another PDF/takeoff tool.
4. Identify relevant sheets, such as roof plans, elevations, details, and specifications.
5. Confirm plan scale or manually calibrate scale from a known dimension.
6. Trace roof areas and relevant line items.
7. Count penetrations, drains, curbs, skylights, equipment, and other roof objects.
8. Calculate roof squares, waste, perimeter/eaves, ridges, hips, valleys, and material-related quantities.
9. Transfer values into Excel, estimating software, or internal bid sheets.
10. Review quantities, compare against scope, and adjust assumptions.
11. Prepare proposal, bid package, or internal estimate.

Common friction:

- Manually finding the right sheets in large plan sets.
- Repeated tracing of roof planes.
- Calibrating scale.
- Switching between PDF tools and Excel.
- Missing small roof objects or details.
- Reworking takeoffs after addenda.
- Lack of confidence in whether all relevant areas were captured.

## Future Assisted Workflow

Target future workflow:

1. Estimator creates a project.
2. Estimator uploads one or more PDF plan files.
3. System extracts pages and identifies candidate roofing sheets.
4. Estimator confirms which sheets should be processed.
5. System detects or asks for scale calibration.
6. AI generates a first-pass roofing takeoff.
7. System displays measured geometry as an overlay on the plan.
8. Estimator reviews roof planes, line measurements, penetrations, and confidence flags.
9. Estimator edits, adds, deletes, or reclassifies geometry.
10. System recalculates quantities immediately.
11. Estimator approves the takeoff.
12. Estimator exports quantities and annotated plans.

The product must make review feel faster than manual tracing. If correcting AI output is slower than starting from scratch, the product fails.

## Core Personas

### Commercial Roofing Estimator

Primary user for v1.

Responsibilities:

- Review bid invitations.
- Perform takeoffs from commercial plan sets.
- Produce quantities for pricing.
- Coordinate with sales, project managers, or owners.

Needs:

- Fast plan ingestion.
- Accurate first-pass measurements.
- Clear overlay showing what was measured.
- Easy correction tools.
- Exports to Excel/CSV/PDF.
- Confidence that quantities are defensible.

### Residential Roofing Estimator

Secondary early persona.

Responsibilities:

- Estimate residential roof jobs from plans, site visits, aerial tools, or photos.
- Produce quick quotes.

Needs:

- Simpler workflows.
- Support for roof facets, slopes, eaves, ridges, valleys, and waste.
- Mobile or tablet-friendly review may matter more than for commercial users.

### Sales Manager

Oversees estimator throughput and bid quality.

Responsibilities:

- Track bid volume.
- Assign opportunities.
- Review whether bids are being completed on time.
- Improve win rate and estimator efficiency.

Needs:

- Visibility into project status.
- Time saved per takeoff.
- Standardized outputs.
- Team-level usage reporting.

### Owner / Operator

Economic buyer, especially in small companies.

Responsibilities:

- Decide whether the software is worth paying for.
- Estimate jobs directly in some companies.
- Care about profitability, speed, and risk.

Needs:

- Obvious ROI.
- Simple billing.
- Trustworthy results.
- Minimal onboarding burden.
- A product that does not disrupt existing workflows.

## Primary Workflow: Commercial Roofing Takeoff

### Start A Project

The estimator creates a project with:

- Project name.
- Customer or general contractor.
- Bid due date.
- Project location.
- Optional internal job number.
- Optional notes.

The system should allow a quick-start path where the estimator uploads first and fills in details later.

### Upload Plans

The estimator uploads PDF plan files.

The system should support:

- Single PDFs.
- Multi-file plan sets.
- Large PDFs.
- Revised plan files and addenda in future versions.

After upload, the system should:

- Show processing status.
- Extract page thumbnails.
- Preserve original files.
- Track upload source and timestamp.

### Select Relevant Sheets

The system should identify likely roofing sheets, but the estimator should confirm.

Signals may include:

- Sheet names.
- Title block text.
- Keywords such as roof plan, reflected roof plan, elevations, details, sections, or specifications.
- Visual roof-like geometry.

The estimator should be able to:

- Include a sheet.
- Exclude a sheet.
- Rename a sheet label.
- Mark a sheet as reference-only.

### Calibrate Scale

The system should attempt automatic scale detection from:

- Title block scale labels.
- Graphic scale bars.
- Known dimension annotations.

If automatic scale detection is uncertain, the estimator should calibrate manually by drawing a line over a known distance and entering the real-world measurement.

Scale should be stored per sheet because plan sets may contain sheets with different scales.

### Generate First-Pass Takeoff

The AI should detect candidate roofing elements:

- Roof planes.
- Eaves/perimeter.
- Ridges.
- Hips.
- Valleys.
- Parapets, if identifiable.
- Penetrations.
- Roof drains.
- Curbs.
- Skylights.
- Equipment pads.
- Notes and labels relevant to roofing scope.

The system should assign confidence to detected elements and flag uncertain areas for review.

### Review Overlay

The estimator reviews measurements directly on top of the rendered plan.

Overlay requirements:

- Detected areas should be color-coded by type.
- Line measurements should have distinct styles.
- Penetrations and objects should use clear markers.
- Low-confidence items should be visually flagged.
- The estimator should be able to toggle layers.
- The estimator should be able to zoom and pan smoothly.

### Correct Geometry

The estimator should be able to:

- Add roof planes.
- Edit polygon vertices.
- Delete incorrect areas.
- Split or merge roof planes.
- Change object classification.
- Add line measurements.
- Edit line endpoints.
- Add or remove penetrations.
- Set slope or pitch where needed.
- Override quantities when necessary.

Corrections should immediately update calculated quantities.

### Approve Takeoff

The estimator marks the takeoff as reviewed or approved.

Approval should capture:

- Approved by.
- Approved timestamp.
- Current quantity summary.
- Version of source PDF.
- Version of detection output.

The system should distinguish between AI-generated, user-edited, and user-approved measurements.

### Export

The estimator exports:

- Quantity summary CSV.
- Excel-ready quantities.
- Annotated PDF with overlays.
- Measurement detail report.

Exports should include enough detail for the estimator to trust and reuse the output without logging back into the product.

## Human Verification Workflow

The product experience should make AI assistance visible and reviewable.

Important concepts:

- The AI proposes measurements.
- The estimator verifies them.
- The product tracks what changed.
- The final output is explicitly human approved.

Verification states:

- Not processed.
- Processing.
- Needs review.
- Reviewed with edits.
- Approved.
- Exported.

Each detected item should have a status:

- AI detected.
- AI detected, user confirmed.
- AI detected, user edited.
- User added.
- User deleted.
- Ignored.

## Workflow Metrics

The product should eventually measure:

- Upload-to-first-result time.
- Review time.
- Number of AI-detected objects.
- Number of user corrections.
- Percentage of measurements edited.
- Export frequency.
- Projects completed per user.
- Repeat use across bids.

These metrics help validate whether the product is actually saving time.

## Future Workflow Considerations

### Flooring

Likely workflow changes:

- Detect rooms and floor areas.
- Identify material zones.
- Measure transitions and baseboards.
- Calculate waste by material type.

### Painting

Likely workflow changes:

- Detect walls, ceilings, doors, windows, and trim.
- Calculate wall area and subtract openings.
- Support interior and exterior workflows.

### Siding

Likely workflow changes:

- Work from elevations.
- Detect facade areas, openings, trim, corners, and gables.
- Calculate siding area and trim lengths.

### Drywall

Likely workflow changes:

- Detect wall areas, ceiling areas, openings, and sheet counts.
- Support board type, thickness, and waste assumptions.

The shared workflow remains: upload plans, select sheets, calibrate scale, detect geometry, review overlay, correct, approve, export.

