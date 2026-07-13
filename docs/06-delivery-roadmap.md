# Delivery Context

## Goal

Define how the product moves from concept to working MVP, private alpha, paid beta, and later trade expansion.

This document covers:

- Acceptance criteria.
- MVP release boundaries.
- Private alpha plan.
- Roadmap phases.
- Launch readiness.
- Expansion strategy from roofing into adjacent trades.

The purpose is to make the work executable without losing the product discipline established in the earlier docs.

## Delivery Principles

### Prove The Workflow Before Scaling The Platform

The first goal is not to support every kind of plan or every roofing scenario. The first goal is to prove that a real estimator can upload real roofing plans, review AI-assisted measurements, correct them, and export useful quantities faster than manual takeoff.

### Private Alpha Before Public Launch

The first users should be known, reachable, and willing to give honest feedback.

Ideal first users:

- Dad's roofing company.
- One or two additional roofing estimators.
- A friendly residential roofer if available.

### Accuracy Must Be Reviewable

The product should not move to paid usage until it clearly communicates uncertainty and lets users correct AI output quickly.

### Keep MVP Narrow

MVP should prove:

- PDF upload works.
- Relevant sheets can be selected.
- Scale can be confirmed.
- AI can produce useful first-pass roof geometry.
- The estimator can review and correct geometry.
- Quantities recalculate.
- Exports are usable.

Everything else is secondary.

## MVP Definition

### MVP Must Include

- Account login.
- Workspace/project model.
- PDF upload.
- Page extraction and thumbnails.
- Sheet selection.
- Scale detection or manual scale calibration.
- Roofing first-pass processing.
- Plan viewer with overlays.
- Basic geometry edit tools.
- Quantity summary.
- Review flags.
- Approval status.
- CSV export.
- XLSX-compatible export.
- Annotated PDF export.
- Basic job status and failure handling.

### MVP Should Not Include

- Multi-trade production support.
- Proposal generation.
- Supplier pricing.
- Labor estimating.
- CRM.
- Accounting.
- Scheduling.
- Native iOS or Android.
- Complex team permissions.
- Advanced analytics.
- Public marketplace integrations.

## Acceptance Criteria Themes

Every feature should satisfy these themes:

- The next action is obvious.
- The user can recover from mistakes.
- AI output is visible, inspectable, and editable.
- Quantities are traceable to plan geometry.
- Exports match the reviewed state.
- Errors are understandable.
- The workflow saves time versus manual takeoff.
- The feature does not require unnecessary configuration.

## Feature Acceptance Criteria

### Account And Workspace

Acceptance criteria:

- User can sign up, sign in, and sign out.
- User belongs to at least one workspace.
- Projects are scoped to the user's workspace.
- A user cannot access another workspace's projects or files.
- Basic account errors are clear and recoverable.

### Project Creation

Acceptance criteria:

- User can create a project with only a project name.
- User can optionally enter customer, address, bid date, job number, and notes.
- User can upload a PDF immediately after creating a project.
- Project status updates as plans are uploaded, processed, reviewed, approved, and exported.
- User can return to an in-progress project later.

### PDF Upload

Acceptance criteria:

- User can upload at least one PDF plan file.
- Upload progress is visible.
- Uploaded file is stored privately.
- Original filename is preserved.
- User sees a clear error if upload fails.
- Password-protected or unreadable PDFs show actionable messages.
- Uploading a large file does not block the UI indefinitely.

### Page Extraction

Acceptance criteria:

- System creates page records for each PDF page.
- System creates thumbnails for sheet selection.
- System creates rendered images or tiles for the plan viewer.
- User can see extraction status.
- Failed extraction preserves the original file and allows retry.

### Sheet Selection

Acceptance criteria:

- System recommends likely roofing sheets when possible.
- User can select, exclude, or mark sheets as reference-only.
- User can override AI recommendations.
- User can proceed with manually selected sheets even if recommendation fails.
- Sheet status is clear.

### Scale Detection And Calibration

Acceptance criteria:

- System attempts to detect scale from sheet text or graphics.
- User can confirm detected scale.
- User can manually calibrate by drawing a known-distance line.
- Scale is stored per sheet.
- Measurements cannot be presented as reliable if scale is missing or uncertain.
- Scale changes trigger quantity recalculation.

### AI First-Pass Takeoff

Acceptance criteria:

- User can start processing selected roofing sheets.
- Processing status is visible.
- System creates roof-related measurement candidates.
- System stores AI confidence and source sheet for each candidate.
- Processing failure is visible and retryable.
- AI results are treated as draft until reviewed.

### Plan Viewer

Acceptance criteria:

- User can open a processed sheet.
- User can pan and zoom smoothly on typical plan sheets.
- User can toggle measurement layers.
- User can select a measurement on the plan.
- Selected measurement shows details.
- Low-confidence items are visually distinguishable.
- Plan remains readable under overlays.

### Geometry Editing

Acceptance criteria:

- User can add, edit, and delete roof plane polygons.
- User can add, edit, and delete line measurements.
- User can add, edit, and delete object markers.
- User edits update measurement status.
- Quantities recalculate after edits.
- User can tell AI-created, edited, and user-added items apart.

### Review Queue

Acceptance criteria:

- System creates review items for uncertain scale, low-confidence geometry, unclosed polygons, duplicates, and other issues.
- User can click a review item and jump to the relevant plan area.
- User can resolve or ignore each review item.
- Project review status updates as issues are handled.
- Approval clearly indicates unresolved critical review items.

### Quantity Summary

Acceptance criteria:

- User can see total roof area.
- User can see squares.
- User can set or view waste percentage.
- User can see waste-adjusted area.
- User can see linear totals for eaves/perimeter, ridges, hips, and valleys.
- User can see counts for penetrations, drains, curbs, skylights, and equipment when detected.
- Summary updates after geometry edits.
- Summary distinguishes draft, reviewed, and approved states.

### Approval

Acceptance criteria:

- User can approve a reviewed takeoff.
- Approval captures user, timestamp, source files, selected sheets, and quantity summary.
- Approval is blocked or clearly warned when critical review items remain.
- Reopening an approved takeoff creates or implies a new version.
- Export can reference the approved version.

### Exports

Acceptance criteria:

- User can export CSV quantities.
- User can export Excel-compatible quantities.
- User can export annotated PDF.
- Export includes project metadata, source sheets, scale, quantities, assumptions, and status.
- Draft exports are clearly marked as draft.
- Export files are privately stored and downloadable.
- Export failure is visible and retryable.

### Cost Controls

Acceptance criteria:

- System processes only selected sheets by default.
- Reprocessing is explicit.
- AI usage is logged per project.
- Large or expensive jobs have guardrails.
- Failed jobs do not repeatedly incur uncontrolled AI cost.

## Roadmap Phases

### Phase 0: Discovery And Ground Truth

Goal:

Validate the actual roofing workflow and collect real plan sets.

Key work:

- Interview Dad's roofing company.
- Watch one or more real takeoffs.
- Collect example plan PDFs.
- Document current manual process.
- Identify exact quantities needed for bids.
- Define supported roofing systems for MVP.
- Create manually verified baseline takeoffs.

Exit criteria:

- At least 5 real plan sets collected.
- At least 2 manually verified takeoff examples.
- Clear MVP quantity list.
- Clear first-user workflow.

### Phase 1: Technical Spike

Goal:

Prove the hardest technical pieces before building the whole app.

Key work:

- Parse sample PDFs.
- Render sheets to images.
- Extract embedded text.
- Run OCR if needed.
- Detect or manually set scale.
- Test basic roof geometry detection approaches.
- Calculate area and line quantities from sample geometry.
- Generate an annotated PDF proof of concept.

Exit criteria:

- One real plan sheet can be rendered, calibrated, annotated, and measured.
- A basic quantity summary can be generated.
- Main unknowns around PDF quality and scale are documented.

### Phase 2: Clickable Product Prototype

Goal:

Prove the user flow before investing heavily in AI accuracy.

Key work:

- Build project shell.
- Add upload UI.
- Add sheet thumbnails.
- Add plan viewer.
- Add manual calibration.
- Add hand-drawn geometry tools.
- Add live quantity summary.
- Add CSV/XLSX export.

Exit criteria:

- User can manually complete a basic takeoff in the app.
- UI flow feels clean and understandable.
- Geometry and quantity model is usable.

### Phase 3: AI-Assisted Private Alpha

Goal:

Add first-pass AI assistance and test with friendly roofing users.

Key work:

- Add AI sheet recommendation.
- Add first-pass roofing detection.
- Add review flags.
- Add correction workflow.
- Add annotated PDF export.
- Track corrections and time saved.
- Run on real jobs with known users.

Exit criteria:

- At least one roofing estimator completes multiple takeoffs.
- Review plus correction is faster than manual tracing on some supported plans.
- Users understand when to trust and when to correct the AI.
- Top failure modes are known.

### Phase 4: Paid Beta

Goal:

Test willingness to pay and operational reliability.

Key work:

- Add Stripe billing.
- Add subscription limits.
- Improve onboarding.
- Improve processing reliability.
- Add basic admin/customer support tools.
- Add usage and cost tracking.
- Improve exports based on alpha feedback.

Exit criteria:

- A small number of companies are willing to pay.
- Processing costs are understood.
- Support burden is manageable.
- Beta users return for repeated bids.

### Phase 5: Roofing V1 Launch

Goal:

Launch a focused commercial roofing takeoff assistant.

Key work:

- Polish core UI.
- Harden security and access controls.
- Improve job reliability.
- Add stronger error handling.
- Publish focused landing page.
- Create demo video.
- Build SEO pages for roofing takeoff intent.
- Add referral path.

Exit criteria:

- Public users can sign up and complete the core workflow.
- Product has clear pricing.
- Core workflow is documented.
- Support and monitoring are in place.

### Phase 6: Roofing Depth

Goal:

Increase value inside roofing before expanding too broadly.

Possible work:

- Better low-slope commercial roofing support.
- Better steep-slope roof plane detection.
- Material assumptions.
- Company templates.
- Addenda comparison.
- More export formats.
- Team review.
- Bluebeam-friendly export if feasible.
- Supplier quote request workflow later.

Exit criteria:

- Roofing users have enough depth to stay subscribed.
- Common roofing edge cases are understood.
- Product has repeatable acquisition channels.

### Phase 7: Adjacent Trade Expansion

Goal:

Use the same platform to expand into other measurement modules.

Expansion should happen only after roofing has traction or a strong reason emerges from customer demand.

## Expansion Strategy

The platform should expand by adding trade modules over shared infrastructure.

Shared platform capabilities:

- PDF ingestion.
- Sheet selection.
- Scale calibration.
- Plan viewer.
- Geometry editing.
- Measurement engine.
- Review workflow.
- Export engine.
- User/workspace/project model.

Trade-specific modules define:

- Sheet types.
- Detection targets.
- Measurement categories.
- Quantity formulas.
- Export templates.
- Review flags.
- Default assumptions.

## Expansion Order

### 1. Roofing

Why first:

- Direct access to domain expertise.
- Clear pain.
- High-value bid workflow.
- Strong fit for AI-assisted measurement.

Primary measurements:

- Roof planes.
- Squares.
- Eaves/perimeter.
- Ridges.
- Hips.
- Valleys.
- Penetrations.
- Drains.
- Curbs.
- Skylights.
- Equipment.

### 2. Flooring

Why next:

- Geometry is often simpler.
- Room/area detection maps well to existing plan processing.
- Outputs are clear and commercially valuable.

Primary measurements:

- Room areas.
- Material zones.
- Transitions.
- Baseboards.
- Doorways.
- Waste by material.

### 3. Painting

Why next:

- Strong demand for area and opening calculations.
- Can reuse room, wall, door, and window detection.

Primary measurements:

- Wall area.
- Ceiling area.
- Doors.
- Windows.
- Trim.
- Interior/exterior zones.

### 4. Siding

Why next:

- Similar area-plus-openings workflow.
- Requires elevation understanding.

Primary measurements:

- Facade areas.
- Gables.
- Corners.
- Openings.
- Trim.
- Siding waste.

### 5. Drywall

Why next:

- Uses walls, ceilings, openings, and sheet-count logic.
- May require more construction-specific assumptions.

Primary measurements:

- Wall area.
- Ceiling area.
- Openings.
- Board counts.
- Waste.
- Material type.

## Expansion Gate Criteria

Do not add a trade just because the platform can.

Add a new trade when:

- Roofing workflow has meaningful usage or revenue.
- There is direct access to users in the new trade.
- The new trade can reuse most platform primitives.
- The new module has a clear MVP quantity list.
- The team can support the added domain complexity.

## Launch Readiness Checklist

Before paid beta:

- Real user can complete upload-to-export.
- At least 5 real plan sets tested.
- Failed processing is recoverable.
- AI costs are logged.
- User data is private by workspace.
- Export output is usable by the first roofing company.
- Feedback loop is in place.

Before public launch:

- Pricing is live.
- Terms and privacy policy exist.
- Basic support path exists.
- Error monitoring is live.
- Backups are configured.
- Landing page is clear.
- Demo video exists.
- Core workflow has been repeated by users outside the founder's immediate help.

## Key Risks To Revisit

- AI accuracy may not be good enough on real roofing plans.
- Manual correction may take as long as manual takeoff.
- Scale detection may be unreliable.
- Large PDFs may create performance issues.
- AI costs may exceed pricing assumptions.
- Roofing workflows may vary more than expected.
- Users may want full estimating too early.
- Marketing may be slower than product development.

## Next Build Step

The best next step is a technical spike using real roofing plan PDFs.

The spike should answer:

- Can we reliably render and inspect the PDF pages?
- Can we detect or manually calibrate scale?
- Can we represent roof geometry in a stable coordinate model?
- Can we calculate areas and line lengths accurately from user-drawn geometry?
- Can we generate a useful annotated output?

If the answer is yes, build the manual takeoff prototype before adding AI. A strong manual geometry workflow gives the AI something useful to assist.

