# DocuFlow feature checklist

Use this checklist to track what a person who enters supplier invoices can actually do in DocuFlow. The [product and technical blueprint](blueprint/docuflow-blueprint.md) defines the scope, data model and milestone acceptance criteria.

Update the relevant item in the PR that delivers or changes its behavior. Check it when its acceptance criteria have been verified, and include the Jira issue key and PR link beside the completed item. Keep test evidence in the PR and planning status in Jira. Split a partly delivered item if the two outcomes can be verified independently.

## Early OCR feasibility

- [ ] Process a permitted sample of supplier invoices, compare the extracted invoice numbers, amounts and line items with the originals, and record whether the provider is suitable for the M3 integration.

## M0 — Development foundation

- [ ] A developer can start the web app, API and local PostgreSQL instance by following the README and example environment configuration.
- [ ] Alembic can create the schema on a clean database, the API connects through SQLAlchemy, and the health endpoint passes a smoke test.

## M1 — Accounts and workspaces

- [ ] A user can register, sign in, retrieve their current account and sign out. Passwords are stored as hashes.
- [ ] A user can create a workspace, select it and see its members.
- [ ] Backend authorization checks workspace membership and role. Tests cover attempts to access another workspace by supplying its resource IDs.

## M2 — Document upload and library

- [ ] A user can upload a single PDF, JPG or PNG by file picker or drag and drop and see the filename, type and size.
- [ ] The API rejects files with unsupported content or excessive size, and the upload screen explains the error.
- [ ] Each accepted upload creates a document record with its workspace, uploader, metadata and checksum. The original is stored privately under a generated key.
- [ ] Workspace members can list their documents, open a document and preview or download its original through an authorized, time-limited link.
- [ ] An authorized user can delete a document according to the documented retention and deletion policy, covering the stored file and its metadata.

## M3 — Invoice extraction and validation

- [ ] The OCR adapter processes a representative invoice and records the provider, raw response and normalized snapshot for that extraction run.
- [ ] Invoice headers and individual line items map to the canonical schema. Unreadable values remain null, and tax identifiers retain leading zeros.
- [ ] Dates, currency and decimal amounts use the documented formats. Mapping and normalization tests cover the input formats used in the pilot.
- [ ] Missing fields, invalid dates and inconsistent line or invoice totals produce review feedback. Arithmetic checks respect the configured rounding tolerance.

## M4 — Background processing

- [ ] An accepted upload returns a document ID and queued status while a Celery worker processes the job through Redis.
- [ ] A user can follow processing through to review or failure. The details show the provider, run history, timing, retry count and an actionable, sanitized error when applicable.
- [ ] A retry creates a new extraction run and preserves earlier results. Timeouts, bounded retries and backoff prevent indefinite processing.
- [ ] Repeated delivery of a job leaves one invoice per document and preserves approved data. A failed job leaves the API available.

## M5 — Human review and approval

- [ ] A reviewer can inspect the original beside the extracted header, line items and validation warnings.
- [ ] A reviewer can correct header fields and individual line items, save, reopen and see the corrections and updated validation results.
- [ ] A user with the appropriate workspace permission can explicitly approve an invoice. The history identifies who edited or approved it, when, and which values changed.

## M6 — Export and dashboard

- [ ] A user can search by filename or invoice number and filter the library by status, date range and vendor.
- [ ] A user can select one or more approved invoices and download a CSV that opens in a spreadsheet with the expected fields and line items.
- [ ] The equivalent JSON export conforms to the documented invoice schema and preserves decimal values and nulls.
- [ ] Export creation and download enforce workspace authorization and approval status. Download links expire.
- [ ] The dashboard shows totals, invoices awaiting review, approved and failed documents, recent activity and an upload action.

## M7 — Release readiness

- [ ] Unit and integration tests cover the critical rules, persistence, storage, queue, worker and provider mapping. Routine runs use a provider test double.
- [ ] An end-to-end test registers a user, creates a workspace, uploads an invoice, waits for processing, edits a field, approves it and verifies the downloaded CSV.
- [ ] Failure-path tests cover invalid and oversized files, provider failure and retry, cross-workspace access and attempts to export an unapproved invoice.
- [ ] A documented evaluation on authorized samples reports header and line-item accuracy, missing fields and corrections, with the sample size and input mix.
- [ ] Upload acknowledgement, queue wait and OCR duration are measurable separately. The pilot also measures active review time and time to usable output against manual entry.
- [ ] API and worker health, sanitized structured logs, usage limits and cost per document can be inspected. Deployment instructions cover private storage, secrets and database backups.
- [ ] Another developer can follow the setup and architecture documentation and demonstrate the full deployed workflow using permitted sample data.

## After the MVP

Revisit these items when pilot users show a need. They do not count toward MVP completion.

- [ ] Batch upload
- [ ] Duplicate detection
- [ ] Vendor management
- [ ] Purchase order extraction
- [ ] Invoice-to-purchase-order matching
- [ ] Additional locales and currency formats
- [ ] Email import
- [ ] Custom extraction fields
- [ ] Webhooks
- [ ] Export templates
