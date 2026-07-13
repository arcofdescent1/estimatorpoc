# Product Definition Context

## Product Definition Goal

Define the user-facing product behavior for the first roofing-focused version of the AI-assisted takeoff platform.

This document is the heart of the product. It describes what the product must feel like, what the user can do, what information is shown, how AI output is verified, and how the estimator gets from raw plans to usable quantities.

The product should feel:

- Intuitive.
- Fast.
- Calm.
- Obvious.
- Trustworthy.
- Clean.
- Professional.
- Focused.

The user should never feel like they are operating an AI experiment. They should feel like they are using a polished estimating assistant that happens to use AI to remove tedious work.

## Product Principles

### Review Beats Magic

The product should not pretend to be perfectly automatic. AI output should always be visible, inspectable, editable, and approvable.

The estimator should quickly understand:

- What the AI found.
- What the AI is unsure about.
- What has been edited.
- What has been approved.
- What will appear in the export.

### Fewer Choices, Better Defaults

Most users should be able to complete a basic takeoff without configuring the system.

Defaults should cover common roofing workflows:

- Waste percentage.
- Units.
- Export format.
- Layer colors.
- Measurement categories.
- Confidence thresholds.

Advanced settings should exist, but they should not dominate the primary workflow.

### Work On The Plan, Not Around It

The plan viewer is the center of the product.

Most actions should happen directly on the plan:

- Review detections.
- Edit roof planes.
- Adjust lines.
- Add objects.
- Calibrate scale.
- Toggle layers.
- Inspect confidence.

Side panels should support the work without becoming the work.

### Trust Is A UI Feature

Accuracy is not only a model problem. It is also a product problem.

The interface must help users trust the output by showing:

- Source plan sheet.
- Scale.
- Measurement type.
- AI confidence.
- Edit history.
- Approval status.
- Quantity calculation assumptions.

### Export Is The Payoff

The product only creates business value when the estimator can use the output in their existing bid workflow.

Exports must be clear, predictable, and compatible with Excel and existing estimating tools.

## Core Product Scope

### In Scope For Roofing MVP

- User account and company workspace.
- Project creation.
- PDF upload.
- Plan page extraction.
- Candidate roofing sheet detection.
- Sheet selection.
- Scale detection and manual calibration.
- AI first-pass roof takeoff.
- Plan overlay review.
- Geometry correction tools.
- Quantity summary.
- Approval workflow.
- CSV export.
- Excel-compatible export.
- Annotated PDF export.
- Basic project history.

### Out Of Scope For Roofing MVP

- Full estimating.
- Proposal generation.
- Supplier pricing.
- Labor costing.
- CRM.
- Invoicing.
- Scheduling.
- Accounting integrations.
- Full project management.
- Offline native mobile app.
- Multi-trade production workflows.
- Automatic bid submission.
- Full replacement for Bluebeam, PlanSwift, or STACK.

## Information Architecture

Primary navigation should be minimal.

Recommended top-level areas:

- Projects.
- Templates or Settings.
- Team.
- Account/Billing.

For MVP, the product can likely start with:

- Projects.
- Settings.
- Account.

The project workspace is the primary experience and should contain:

- Plan viewer.
- Sheet list.
- Measurement layers.
- Quantity summary.
- Review queue.
- Export actions.

## Project Model

Each project represents one bid opportunity or takeoff package.

Project fields:

- Project name.
- Customer or general contractor.
- Project address.
- Bid due date.
- Internal job number.
- Project type.
- Notes.
- Created by.
- Created date.
- Last updated date.
- Status.

Project statuses:

- Draft.
- Plans uploaded.
- Processing.
- Needs review.
- Reviewed.
- Approved.
- Exported.
- Archived.

The product should allow the fastest possible start:

- User can create a project by uploading a PDF first.
- Required project metadata can be completed later.

## Upload Experience

### Upload Entry Points

Users should be able to upload from:

- Empty project screen.
- Project detail page.
- Drag-and-drop zone.
- File picker.

Future integrations may include:

- Email forwarding.
- Cloud storage.
- General contractor portals.

### Upload Behavior

The upload experience should:

- Support one or more PDF files.
- Show upload progress.
- Show processing status after upload.
- Preserve original filenames.
- Warn if a file appears unsupported or corrupted.
- Allow users to continue working while processing runs.

### Upload States

States:

- Empty.
- Drag active.
- Uploading.
- Uploaded.
- Extracting pages.
- Processing failed.
- Ready for sheet selection.

Error messages should be plain and actionable.

Good:

> We could not read this PDF. Try exporting a flattened copy and upload again.

Bad:

> Parse error 415.

## Sheet Selection

Large plan sets often contain many non-roofing pages. The product must reduce noise.

### Sheet List

Each extracted sheet should show:

- Thumbnail.
- Sheet number.
- Sheet title.
- Detected discipline or category.
- Processing recommendation.
- Status.

Sheet statuses:

- Recommended.
- Selected.
- Excluded.
- Reference only.
- Processed.
- Needs scale.
- Needs review.

### AI Sheet Recommendations

The system should recommend sheets likely relevant to roofing.

Recommendation inputs may include:

- Title block OCR.
- Sheet naming.
- Keywords.
- Visual geometry.
- Plan symbols.

The user must be able to override recommendations.

### Sheet Actions

The user can:

- Select for takeoff.
- Exclude.
- Mark as reference only.
- Rename sheet label.
- Open full sheet.
- Reprocess sheet.

The sheet selection interface should make the default path obvious:

> Review recommended roof sheets, then continue.

## Plan Viewer

The plan viewer is the main working surface.

### Viewer Requirements

The viewer must support:

- Smooth zoom.
- Smooth pan.
- Fit to screen.
- Actual size or calibrated scale view.
- Page navigation.
- Layer toggles.
- Measurement selection.
- Hover and click inspection.
- Keyboard shortcuts later, but not required for MVP.

### Viewer Layout

Recommended layout:

- Left panel: sheet thumbnails and layers.
- Center: plan canvas.
- Right panel: selected item details, review queue, and quantity summary.
- Top bar: project name, status, scale, review state, export.
- Bottom or floating toolbar: measurement/edit tools.

The interface should avoid visual clutter. The plan should remain the dominant object.

## Measurement Layers

Measurement layers make the AI output understandable.

Core roofing layers:

- Roof planes.
- Eaves/perimeter.
- Ridges.
- Hips.
- Valleys.
- Penetrations.
- Drains.
- Curbs.
- Skylights.
- Equipment.
- Notes/labels.
- Low-confidence items.

Each layer should be toggleable.

Layer behavior:

- Turning a layer off hides its overlay but does not remove measurements.
- Low-confidence items should be easy to isolate.
- Selected items should visually stand out.
- User-edited items should be distinguishable from untouched AI detections.

## Visual Language

The UI should be quiet and work-focused.

Visual style:

- Neutral background.
- High-contrast plan canvas.
- Clear but restrained accent colors.
- Minimal decoration.
- Compact controls.
- Consistent icon buttons.
- Tables and summaries optimized for scanning.

Avoid:

- Marketing-style hero sections inside the app.
- Decorative cards around everything.
- Large empty dashboard surfaces.
- Playful gradients.
- Overly animated AI branding.
- Dense enterprise toolbars that overwhelm new users.

The product should feel more like a refined professional tool than a startup landing page.

## AI First-Pass Takeoff

### Processing Trigger

Processing can begin after:

- User selects sheets.
- Scale is detected or calibrated.
- User clicks process.

For a simplified MVP, processing can auto-start for selected sheets once scale is available.

### Processing Feedback

The system should show:

- Current stage.
- Sheet being processed.
- Estimated time remaining if available.
- Partial completion if multiple sheets are involved.

Processing stages:

- Preparing PDF.
- Reading sheet text.
- Detecting scale.
- Finding roof geometry.
- Calculating measurements.
- Building review overlay.

### Processing Output

The AI should produce:

- Detected geometry.
- Measurement classification.
- Calculated quantities.
- Confidence score.
- Review flags.
- Source sheet reference.

The user should see results as a reviewable draft, not a final answer.

## Human Verification Workflow

Verification is central to the product.

### Takeoff Review States

Project-level review states:

- Not started.
- Processing.
- Needs review.
- In review.
- Reviewed.
- Approved.
- Exported.

Item-level review states:

- AI detected.
- Confirmed.
- Edited.
- User added.
- Deleted.
- Ignored.

### Review Queue

The review queue should guide the estimator through items that need attention.

Queue categories:

- Missing or uncertain scale.
- Low-confidence roof planes.
- Unclosed polygons.
- Possible duplicate measurements.
- Small isolated areas.
- Unclassified linework.
- Potential penetrations.
- Sheets with no detected roof geometry.

Each queue item should:

- Zoom to the relevant plan area.
- Explain the concern in plain language.
- Offer direct actions.

Example:

> This roof plane has low confidence. Confirm, edit shape, or ignore.

### Confirming AI Output

The user should be able to confirm:

- A single measurement.
- All visible measurements in a layer.
- All measurements on a sheet.

Bulk confirm actions should be reversible or require clear review context.

### Editing AI Output

Editing should feel like correcting a drawing, not filling out a form.

Supported edits:

- Move polygon vertex.
- Add polygon vertex.
- Delete polygon vertex.
- Split polygon.
- Merge polygons.
- Draw new polygon.
- Delete polygon.
- Change measurement type.
- Draw line measurement.
- Move line endpoint.
- Add object marker.
- Change object type.
- Enter manual quantity override.

Every edit should update quantities immediately.

### Approval

Approval means the estimator accepts the takeoff as ready for export.

Approval should:

- Require all critical review flags to be resolved or explicitly ignored.
- Capture approver.
- Capture timestamp.
- Freeze a version of the quantity summary.
- Allow later reopening with a clear version change.

The product should make approval feel lightweight, not bureaucratic.

## Quantity Summary

The quantity summary should always be visible or one click away.

Core roofing quantities:

- Total roof area.
- Total squares.
- Waste percentage.
- Area with waste.
- Eave/perimeter length.
- Ridge length.
- Hip length.
- Valley length.
- Penetration count.
- Drain count.
- Curb count.
- Skylight count.
- Equipment count.

Future quantities:

- Starter.
- Drip edge.
- Underlayment.
- Fasteners.
- Membrane rolls.
- Insulation board count.
- Flashing.
- Coping.

### Quantity Summary Behavior

The summary should:

- Update live as geometry changes.
- Show units clearly.
- Distinguish measured values from derived values.
- Allow simple assumptions to be edited.
- Indicate whether results are draft, reviewed, or approved.

### Assumptions

Common assumptions:

- Waste percentage.
- Unit system.
- Rounding rules.
- Slope adjustment.
- Material-specific conversion.

Assumptions should be editable per project and eventually savable as company defaults.

## Exports

Exports are part of the product's core value.

### MVP Export Types

Required:

- CSV quantity summary.
- Excel-compatible spreadsheet.
- Annotated PDF.

Useful next:

- Detailed measurement report.
- JSON export for integrations.
- Bluebeam-friendly markup export if feasible.

### Export Content

Exports should include:

- Project name.
- Customer or general contractor.
- Source file names.
- Sheet names.
- Scale used.
- Quantity summary.
- Measurement details.
- Waste assumptions.
- Approval status.
- Export timestamp.

Annotated PDF should include:

- Original plan sheet.
- Measurement overlays.
- Legend.
- Optional quantity summary.

### Export UX

The export action should be visible but not intrusive.

Recommended behavior:

- Export button in project header.
- Export modal or panel with format choices.
- Clear indication if takeoff is not approved.
- Option to export draft with a visible draft label.

## Settings

Settings should start small.

Company settings:

- Company name.
- Default units.
- Default waste percentage.
- Default export format.
- Team members.

Project settings:

- Units.
- Waste percentage.
- Rounding rules.
- Measurement categories.

User settings:

- Name.
- Email.
- Notification preferences.

Avoid extensive configuration in v1.

## Empty States

Empty states should help users take the next action without explaining the whole product.

Examples:

- No projects: "Upload plans to start your first takeoff."
- No selected sheets: "Select the roof sheets you want measured."
- No scale: "Set scale before measurements can be calculated."
- No review flags: "No flagged items remain."
- No exports: "Export approved quantities when the takeoff is ready."

## Error States

Errors should be clear, recoverable, and specific.

Important error cases:

- PDF cannot be read.
- PDF is password protected.
- File is too large.
- Upload interrupted.
- Scale cannot be detected.
- Processing failed.
- AI output is unavailable.
- Export failed.

Error messages should say:

- What happened.
- What the user can do.
- Whether their work was saved.

## Collaboration And Team Behavior

MVP can be simple, but the model should allow future team workflows.

Initial team behavior:

- Users belong to a company workspace.
- Projects belong to a workspace.
- A project has an owner.
- A project can be viewed by workspace members.

Future team behavior:

- Assign projects.
- Comment on measurements.
- Request review.
- Lock approved takeoffs.
- Activity history.

## Notifications

MVP notifications should be minimal.

Useful notifications:

- Processing complete.
- Export ready.
- Processing failed.

Channels:

- In-app notification.
- Email later if processing time is long.

## Onboarding

The best onboarding is a successful first takeoff.

Onboarding should guide users through:

1. Upload plans.
2. Confirm sheets.
3. Set scale.
4. Review AI measurements.
5. Export quantities.

Avoid long tutorials. Use lightweight contextual guidance only when needed.

## Primary Interaction Flow

### New Project To Export

1. User clicks New Project.
2. User uploads PDF.
3. System extracts sheets.
4. System recommends roofing sheets.
5. User confirms selected sheets.
6. System detects scale.
7. User confirms or calibrates scale.
8. System generates AI first-pass takeoff.
9. User reviews flagged items.
10. User edits geometry as needed.
11. Quantity summary updates live.
12. User approves takeoff.
13. User exports CSV, spreadsheet, or annotated PDF.

## Secondary Interaction Flows

### Manual Scale Calibration

1. User opens sheet with missing or uncertain scale.
2. User chooses calibrate scale.
3. User draws a line over a known dimension.
4. User enters actual distance.
5. System calculates sheet scale.
6. System applies scale to measurements on that sheet.
7. User confirms.

### Correct A Roof Plane

1. User selects a detected roof plane.
2. Selected plane is highlighted.
3. Side panel shows type, area, confidence, and status.
4. User drags vertices or adds points.
5. System recalculates area.
6. Item status changes to edited.
7. Quantity summary updates.

### Add A Missing Penetration

1. User selects object marker tool.
2. User clicks location on plan.
3. User selects object type.
4. System adds item to count.
5. Item status is user added.
6. Quantity summary updates.

### Export Draft

1. User clicks export before approval.
2. System warns that the takeoff is still draft.
3. User chooses export draft or return to review.
4. Draft export includes visible draft status.

## Field-Level Requirements

### Project Fields

Required:

- Project name.

Optional:

- Customer/general contractor.
- Address.
- Bid due date.
- Internal job number.
- Notes.

System-generated:

- Project ID.
- Workspace ID.
- Created by.
- Created timestamp.
- Updated timestamp.
- Status.

### Sheet Fields

- Sheet ID.
- Project ID.
- Source file ID.
- Page number.
- Sheet number.
- Sheet title.
- Thumbnail URL.
- Rendered image URL.
- Detected discipline.
- User status.
- Scale status.
- Scale value.
- Rotation.
- Processing status.

### Measurement Fields

- Measurement ID.
- Sheet ID.
- Measurement type.
- Geometry type.
- Geometry coordinates.
- Unit.
- Raw measured value.
- Derived value.
- Confidence.
- Review status.
- Source.
- Created timestamp.
- Updated timestamp.

### Export Fields

- Export ID.
- Project ID.
- Format.
- Status.
- File URL.
- Created by.
- Created timestamp.
- Includes draft watermark.
- Approved version ID, if applicable.

## Acceptance Criteria Themes

Detailed acceptance criteria should be written for each feature later. At the product definition level, every feature should satisfy these themes:

- The next action is obvious.
- The user can recover from mistakes.
- AI output is visible and editable.
- Quantities are traceable to plan geometry.
- Exports match the reviewed state.
- Errors are understandable.
- The workflow saves time versus manual takeoff.

## Product Definition Open Questions

- Should the MVP support multiple buildings within one project?
- Should slope/pitch be entered globally, per roof plane, or both?
- Which roofing systems should v1 assume: shingles, membrane, metal, or system-agnostic quantities?
- Should annotated PDF export include all layers or only selected layers?
- Should approval be required before export, or should draft export be allowed?
- Which export format is most valuable for the first roofing company?
- How much manual drawing should be supported before the product starts resembling a full takeoff tool?
- Should the product include a sample plan project for onboarding?

