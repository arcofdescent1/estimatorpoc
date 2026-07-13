# Engineering And Tech Stack Context

## Goal

Define the initial engineering architecture, API boundaries, database model, non-functional requirements, and recommended technology stack for the roofing MVP.

The architecture should support:

- A polished browser-based estimator experience.
- Large PDF uploads.
- Long-running AI processing jobs.
- Editable plan geometry.
- Fast quantity recalculation.
- Reliable exports.
- Future expansion into flooring, painting, siding, and drywall.

## Recommended Stack Summary

Recommended MVP stack:

- Frontend: Next.js, React, TypeScript.
- UI: Tailwind CSS plus a small internal component system, optionally seeded with shadcn/ui patterns.
- Plan canvas: React + a canvas/SVG overlay library such as Konva, PixiJS, or a custom canvas layer.
- Backend app/API: Next.js route handlers/server functions for product CRUD and lightweight API needs.
- Processing service: start with a low-cost Python worker for PDF, AI, CV, geometry, and export work; evolve into FastAPI workers when usage justifies it.
- Database: Supabase Postgres.
- Spatial extension: defer PostGIS until geometry queries become useful; plain JSON geometry is acceptable for the first prototype.
- Auth: Supabase Auth.
- Storage: Supabase Storage.
- Queue: start with a simple Postgres-backed jobs table; graduate to Supabase Queues, pg-boss, BullMQ/Redis, or a managed cloud task queue when volume requires it.
- Billing: Stripe Billing.
- Hosting: Vercel for the web app; cheapest practical worker host at first, then Render, Fly.io, Google Cloud Run, or AWS ECS/Fargate for Python workers when processing demand grows.
- Observability: Sentry plus structured logs.
- Analytics: start with lightweight product events in Postgres; add PostHog or similar after usage justifies it.

Recommended bias:

- Keep the estimator UI in TypeScript.
- Keep heavy document processing and geometry in Python.
- Keep long-running work out of request/response paths.
- Keep the data model modular so future trades add modules, not rewrites.
- Spend money only where it directly reduces product risk.

## Cost-Conscious Architecture Principle

The first version should be architected like a scalable SaaS product but operated like a careful side project.

Use the services already being paid for:

- Vercel for the web application.
- Supabase for Postgres, Auth, Storage, and basic backend infrastructure.

Avoid adding paid infrastructure until the product proves:

- Real users upload real plans.
- The AI output saves meaningful time.
- Users come back for multiple bids.
- Processing volume exceeds what the simple setup can handle.

The important distinction:

- Cheap infrastructure is good.
- Tangled architecture is bad.

The MVP should keep clean boundaries between web app, database, storage, jobs, workers, and AI providers even if those components initially run on inexpensive services.

## Cheap MVP Operating Model

Initial low-cost setup:

- Next.js app hosted on Vercel.
- Supabase Auth for login.
- Supabase Postgres for product data.
- Supabase Storage for PDFs, page renders, thumbnails, and exports.
- Postgres `jobs` table for queue-like behavior.
- One small Python worker process that polls for queued jobs.
- Stripe in test mode until charging starts.
- Minimal analytics stored as product events in Postgres.
- Sentry free tier or basic structured logs.

This setup should support early private alpha usage without introducing unnecessary infrastructure.

The Python worker can run as:

- A local process during development.
- A low-cost always-on service.
- A scheduled or polling worker if usage is extremely low.
- A manually triggered worker for the earliest experiments, if needed.

The product should avoid requiring GPU infrastructure at the beginning. Use external AI APIs sparingly and only on selected sheets.

## Cost Escalation Triggers

Add infrastructure only when a specific constraint appears.

### Add A Real Queue When

- Jobs are frequently stuck or duplicated.
- Multiple workers are needed.
- Retry behavior becomes important.
- Processing status needs better reliability.
- Users are waiting on job throughput.

Possible upgrades:

- Supabase Queues.
- pg-boss.
- Redis/BullMQ.
- Cloud Tasks, SQS, or similar managed queue.

### Add Dedicated Worker Hosting When

- Local or manual workers become operationally annoying.
- Users expect background processing to complete without intervention.
- Processing time exceeds Vercel limits.
- Concurrent jobs become common.

Possible upgrades:

- Render worker.
- Fly.io machine.
- Google Cloud Run.
- AWS ECS/Fargate.

### Add PostGIS When

- JSON geometry becomes hard to validate.
- Spatial queries are needed.
- Geometry operations move into the database.
- Measurement comparison, overlap detection, or spatial indexing becomes important.

Until then, Python/Shapely can handle geometry calculations.

### Add Product Analytics When

- There are enough users to need funnel analysis.
- It is unclear where users abandon the workflow.
- Pricing or onboarding experiments begin.

Until then, store simple events:

- Project created.
- PDF uploaded.
- Sheet selected.
- Scale confirmed.
- Takeoff processed.
- Measurement edited.
- Takeoff approved.
- Export created.

### Add More AI Infrastructure When

- External AI API costs become significant.
- Latency hurts the experience.
- Enough labeled corrections exist to train smaller specialized models.
- Specialized detection models would materially improve accuracy or cost.

## Why Web First

The first production surface should be a web application.

Reasons:

- Estimators commonly work on desktop or iPad with PDFs, Excel, email, and multiple windows.
- Uploading large plan sets is easier in a browser than a phone app.
- Exports to Excel/CSV/PDF are natural from desktop workflows.
- Web gives immediate coverage across Windows, Mac, iPad, Android tablets, and Chromebooks.
- Native iOS can come later as a wrapper or companion app.

Native iOS should be reconsidered when there is a strong need for:

- Jobsite capture.
- Offline workflows.
- Push notifications.
- Camera-first workflows.
- App Store discovery.

## Architecture Overview

Core services:

- Web app.
- API/BFF layer.
- Postgres database.
- Object storage.
- Job queue.
- Python processing workers.
- AI providers.
- Export service.

Processing flow:

1. User uploads PDF through web app.
2. File is stored in object storage.
3. Database records project, file, and pages.
4. Job is enqueued for PDF processing.
5. Worker extracts pages, thumbnails, text, and metadata.
6. User selects sheets and confirms scale.
7. Job is enqueued for takeoff processing.
8. Worker runs AI/CV/geometry pipeline.
9. Measurements are persisted.
10. Web app displays overlays and quantities.
11. User edits geometry.
12. API persists edits and recalculates quantities.
13. User approves and exports.
14. Export job creates CSV/XLSX/PDF files.

## Frontend Architecture

Recommended frontend:

- Next.js App Router.
- TypeScript.
- React components.
- Tailwind CSS.
- Server components for data-heavy page shells.
- Client components for the plan viewer and editing tools.

Key frontend modules:

- Project list.
- Project workspace.
- Upload flow.
- Sheet selection.
- Plan viewer.
- Measurement overlay.
- Review queue.
- Quantity summary.
- Export panel.
- Settings.

Plan viewer should be treated as a specialized product surface, not just another page.

Viewer responsibilities:

- Load rendered sheet image or tiles.
- Display editable geometry overlays.
- Support pan/zoom.
- Handle selection.
- Support drawing and vertex editing.
- Show review flags.
- Sync edits to API.
- Recalculate visible quantities quickly.

## Backend Architecture

The backend should be split by responsibility.

### Product API

Handles:

- Users.
- Workspaces.
- Projects.
- Files.
- Sheets.
- Measurements.
- Review states.
- Exports.
- Billing.

This can live primarily in Next.js route handlers or server actions at MVP scale.

### Processing API

Handles:

- PDF processing.
- Page rendering.
- OCR.
- AI calls.
- Geometry detection.
- Measurement calculation.
- Export generation.

This should live in Python because the PDF/CV/geometry ecosystem is stronger there.

## Queue And Worker Model

Long-running jobs must be asynchronous.

For MVP, this can be implemented with a Postgres `jobs` table in Supabase. A worker polls for queued jobs, marks one as running, processes it, and writes success or failure. This is simple, cheap, and understandable.

The implementation should still use a queue abstraction in code so the app can later move to Supabase Queues, pg-boss, Redis/BullMQ, SQS, or another queue without rewriting product logic.

Job types:

- `pdf.ingest`
- `pdf.render_pages`
- `sheet.classify`
- `scale.detect`
- `takeoff.detect_roofing`
- `takeoff.recalculate`
- `export.csv`
- `export.xlsx`
- `export.annotated_pdf`

Job states:

- Queued.
- Running.
- Succeeded.
- Failed.
- Retrying.
- Canceled.

Each job should store:

- Job type.
- Project ID.
- File ID or sheet ID.
- Status.
- Attempts.
- Error message.
- Started timestamp.
- Completed timestamp.

## API Contract Draft

### Projects

`POST /api/projects`

Creates a project.

Request:

```json
{
  "name": "West Medical Center Roof",
  "customerName": "Acme GC",
  "bidDueDate": "2026-08-15",
  "address": "123 Main St",
  "internalJobNumber": "BID-1042"
}
```

Response:

```json
{
  "id": "project_123",
  "status": "draft"
}
```

`GET /api/projects`

Returns projects for the current workspace.

`GET /api/projects/{projectId}`

Returns project detail, status, files, sheets, and summary counts.

### Files

`POST /api/projects/{projectId}/files/presign`

Creates an upload target for a PDF.

`POST /api/projects/{projectId}/files/complete`

Confirms upload and enqueues PDF ingest.

### Sheets

`GET /api/projects/{projectId}/sheets`

Returns extracted sheets.

`PATCH /api/sheets/{sheetId}`

Updates sheet title, status, rotation, or selection.

`POST /api/sheets/{sheetId}/calibration`

Stores manual scale calibration.

### Processing

`POST /api/projects/{projectId}/process`

Starts or restarts processing for selected sheets.

`GET /api/jobs/{jobId}`

Returns processing status.

### Measurements

`GET /api/sheets/{sheetId}/measurements`

Returns overlay geometry and measurement metadata.

`POST /api/sheets/{sheetId}/measurements`

Creates a user-added measurement.

`PATCH /api/measurements/{measurementId}`

Updates geometry, type, status, or assumptions.

`DELETE /api/measurements/{measurementId}`

Marks a measurement deleted.

### Review

`GET /api/projects/{projectId}/review`

Returns review flags and queue items.

`POST /api/review-items/{reviewItemId}/resolve`

Resolves or ignores a review item.

`POST /api/projects/{projectId}/approve`

Approves the current takeoff version.

### Exports

`POST /api/projects/{projectId}/exports`

Creates an export job.

Request:

```json
{
  "format": "xlsx",
  "includeDraftWatermark": false,
  "includeAnnotatedPlans": true
}
```

`GET /api/exports/{exportId}`

Returns export status and download URL.

## Database Schema Draft

### `workspaces`

- `id`
- `name`
- `created_at`
- `updated_at`

### `users`

- `id`
- `email`
- `name`
- `created_at`
- `updated_at`

### `workspace_members`

- `workspace_id`
- `user_id`
- `role`
- `created_at`

### `projects`

- `id`
- `workspace_id`
- `name`
- `customer_name`
- `address`
- `bid_due_date`
- `internal_job_number`
- `notes`
- `status`
- `created_by`
- `created_at`
- `updated_at`
- `archived_at`

### `plan_files`

- `id`
- `project_id`
- `original_filename`
- `storage_key`
- `mime_type`
- `size_bytes`
- `page_count`
- `status`
- `uploaded_by`
- `created_at`

### `sheets`

- `id`
- `project_id`
- `plan_file_id`
- `page_number`
- `sheet_number`
- `sheet_title`
- `thumbnail_storage_key`
- `render_storage_key`
- `width`
- `height`
- `rotation`
- `classification`
- `selection_status`
- `scale_status`
- `scale_value`
- `scale_unit`
- `processing_status`
- `created_at`
- `updated_at`

### `measurements`

- `id`
- `project_id`
- `sheet_id`
- `type`
- `geometry_type`
- `geometry`
- `source`
- `confidence`
- `review_status`
- `raw_value`
- `derived_value`
- `unit`
- `created_by`
- `created_at`
- `updated_at`
- `deleted_at`

`geometry` can start as JSON. Later it can move to PostGIS geometry columns if spatial querying becomes important.

### `measurement_versions`

- `id`
- `measurement_id`
- `previous_geometry`
- `new_geometry`
- `change_type`
- `changed_by`
- `created_at`

### `review_items`

- `id`
- `project_id`
- `sheet_id`
- `measurement_id`
- `type`
- `severity`
- `message`
- `status`
- `resolved_by`
- `resolved_at`
- `created_at`

### `takeoff_versions`

- `id`
- `project_id`
- `status`
- `summary`
- `approved_by`
- `approved_at`
- `created_at`

### `exports`

- `id`
- `project_id`
- `takeoff_version_id`
- `format`
- `status`
- `storage_key`
- `created_by`
- `created_at`
- `completed_at`

### `jobs`

- `id`
- `workspace_id`
- `project_id`
- `type`
- `status`
- `payload`
- `attempts`
- `error_message`
- `created_at`
- `started_at`
- `completed_at`

Additional low-cost queue fields to consider:

- `locked_by`
- `locked_at`
- `run_after`
- `priority`
- `max_attempts`
- `last_heartbeat_at`

These fields make a simple Postgres-backed queue more reliable without adding another service.

## Non-Functional Requirements

### Performance

Targets for MVP:

- Project list loads in under 2 seconds.
- Plan viewer opens a rendered sheet in under 3 seconds after processing.
- Basic pan/zoom feels immediate.
- Geometry edits recalculate visible quantities in under 500 ms for typical sheets.
- PDF ingestion begins within 10 seconds of upload completion.
- First-pass takeoff target is under 5 minutes for a typical selected roofing sheet, with longer plan sets handled asynchronously.

### Reliability

Requirements:

- Uploaded PDFs must not be lost if processing fails.
- Jobs must be retryable.
- Exports must be reproducible from approved data.
- User edits must not be overwritten by later AI processing without explicit confirmation.
- Processing failures must be visible and recoverable.

### Security

Requirements:

- All projects scoped to workspace.
- Row-level access enforcement.
- Private storage buckets.
- Short-lived signed URLs for file access.
- No public access to uploaded plan files.
- Audit trail for approval and export.
- Secrets stored only in environment-managed secret stores.

### Privacy

Requirements:

- Customer plan files are confidential.
- Do not use uploaded plans for model training without explicit customer permission.
- Provide a future data-retention control.
- Avoid sending full plan sets to external AI providers when smaller page crops or rendered sheets are enough.

### Accuracy And Trust

Requirements:

- Never hide uncertain scale.
- Show confidence and review flags.
- Trace exported quantities back to sheet geometry.
- Preserve AI-original and human-edited states.
- Approval must be explicit.

### Cost Control

Requirements:

- Avoid unnecessary high-resolution AI calls.
- Process only selected sheets by default.
- Cache rendered pages and extracted text.
- Use lower-cost deterministic processing before expensive model calls.
- Track AI cost per project.
- Defer GPU hosting until there is clear need.
- Avoid always-on paid infrastructure beyond the minimum worker.
- Use plan limits during beta to prevent surprise costs.
- Store AI request metadata and estimated cost.
- Make expensive reprocessing an explicit user action.

## Testing Strategy

Test layers:

- Unit tests for geometry calculations.
- Unit tests for quantity conversions.
- API tests for project, sheet, measurement, and export flows.
- Worker tests with sample PDFs.
- Visual tests for plan viewer overlays.
- End-to-end tests for upload-to-export.
- Regression benchmark for known plan sets.

The first serious test investment should be the measurement engine. Bugs there directly harm trust.

## Deployment Strategy

MVP deployment:

- Vercel for Next.js frontend.
- Managed Postgres/Supabase for database.
- Supabase or S3-compatible object storage.
- Python worker on the cheapest reliable host available for private alpha.
- Stripe test mode for billing experiments.

Private alpha should prioritize easy iteration over perfect infrastructure.

Production should add:

- Backups.
- Error monitoring.
- Job monitoring.
- Rate limits.
- Per-workspace storage quotas.
- Cost dashboards.

## Tech Stack Discussion

### Frontend

Recommendation: Next.js + React + TypeScript.

Why:

- Strong fit for web-first SaaS.
- Good path for product pages, authenticated app, API routes, and future marketing site.
- TypeScript helps keep API contracts and geometry data safer.
- Large ecosystem for UI, auth, analytics, and testing.

Alternative:

- Vite + React if the app is treated as a pure SPA with a separate backend.

Recommendation remains Next.js because the product likely needs app UI, account pages, billing, marketing pages, and server-side integration points.

### UI System

Recommendation: Tailwind CSS with a small internal design system.

Use component patterns inspired by shadcn/ui, but avoid blindly importing a huge component catalog.

The interface should feel like a professional estimating tool:

- Compact.
- Neutral.
- High information density.
- Excellent empty/error states.
- Icon-first controls where appropriate.

### Plan Viewer

Candidates:

- Konva for canvas-based 2D editing.
- PixiJS for high-performance rendering.
- SVG overlay for simpler prototype editing.
- Custom canvas for maximum control later.

Recommendation:

- Prototype with SVG or Konva.
- Move to tiled canvas/PixiJS only if performance demands it.

The viewer is a core differentiator, so this choice should be tested with real plan sizes before being locked in.

### Backend

Recommendation: Next.js for product API plus Python FastAPI for processing.

Why:

- Product CRUD is simple and benefits from staying close to the frontend.
- PDF/CV/geometry work is better in Python.
- FastAPI gives a clean service boundary for long-running processing and internal APIs.

### Database

Recommendation: Postgres.

Start with JSON geometry if it speeds up iteration. Add PostGIS when spatial querying, geometry validation, or advanced measurements justify it.

Why:

- Relational structure fits projects, sheets, measurements, approvals, jobs, and exports.
- JSONB can handle evolving AI metadata.
- PostGIS gives a future path for real geometry operations.

### Auth And Storage

Recommendation: Supabase is the preferred MVP option because it is already available and can cover Postgres, Auth, Storage, Realtime, Edge Functions, and possibly Queues.

Alternative:

- Clerk for auth, Neon/RDS for Postgres, S3 for storage.

Supabase likely reduces early infrastructure work and cost. The main caution is to keep business logic portable enough that the app is not trapped if requirements outgrow it.

Practical rule:

- Use Supabase deeply for commodity infrastructure.
- Keep core product logic in application code.
- Avoid scattering measurement and AI logic across database functions unless there is a strong reason.

### AI Providers

Recommendation:

- Use a general vision-capable model for early sheet understanding, scale text interpretation, labels, and uncertain cases.
- Keep measurement calculations deterministic.
- Add specialized CV models after enough labeled data exists.

Avoid:

- Sending every page to an expensive model by default.
- Treating an LLM response as the source of truth for final quantities.

### Billing

Recommendation: Stripe Billing.

It is the default SaaS billing choice, supports subscriptions, and can handle solo/team plans later.

### Mobile Strategy

Recommendation:

- Do not build native iOS or Android for MVP.
- Build responsive web first.
- Make the web app usable on iPad.
- Consider native wrappers later if usage data shows demand.

Potential future mobile:

- React Native/Expo companion app.
- iOS wrapper for account/project viewing.
- Jobsite capture or photo workflows.

## References

- Next.js docs: https://nextjs.org/docs
- Supabase docs: https://supabase.com/docs
- FastAPI docs: https://fastapi.tiangolo.com/
- Stripe Billing docs: https://docs.stripe.com/billing
- PostGIS docs: https://postgis.net/documentation/
