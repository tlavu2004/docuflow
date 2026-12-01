# DocuFlow — Product and Technical Blueprint

| Project detail | Decision |
| --- | --- |
| Version | 1.0 |
| Product | AI document processing SaaS |
| Initial scope | Incoming supplier invoices |
| Development model | One developer using AI assistance, with human review of plans and changes |
| Objectives | Build a useful portfolio project, deploy a working product, and test its commercial potential |

## 1. Executive summary

DocuFlow turns a supplier invoice into structured financial data that a person can check, correct, approve, and export. A user uploads a PDF or image. The application extracts the invoice header and line items, normalizes the values, checks them for inconsistencies, and presents them alongside the source document. After approval, the user can export CSV or JSON for use in another tool.

```text
Upload invoice
  ↓
Store original file
  ↓
Queue extraction job
  ↓
Extract invoice data with OCR and document understanding
  ↓
Normalize structured data
  ↓
Validate fields and business rules
  ↓
Review and correct against the source
  ↓
Approve invoice
  ↓
Export CSV or JSON
```

### What the MVP must demonstrate

A user can complete the following workflow in one workspace.

1. Sign in and select a workspace.
2. Upload one invoice as a PDF or image.
3. Track its processing status.
4. Inspect the extracted header fields and line items.
5. Identify missing values and fields that need attention.
6. Correct inaccurate data.
7. Approve the invoice.
8. Export the approved data as CSV or JSON.

The success criterion is one complete, usable workflow. Additional AI features and architectural complexity can wait until the workflow works reliably.

## 2. Market opportunity and target users

### 2.1. Why document processing?

Businesses receive operational data in PDFs, scanned images, email attachments, and forms. Staff read the documents, re-enter the values in a spreadsheet or accounting system, and check their work.

- The work repeats and the time it takes can be measured.
- The source is a document and the downstream tool expects structured data.
- Transcription errors take time and money to correct.
- A person can resolve uncertain readings by inspecting the source.
- Existing workflows can accept structured output through CSV, spreadsheets, or an API.

Commercial document AI services offer a starting point for extraction. Azure's prebuilt invoice model and Google Document AI's Invoice Parser extract header fields and line items. DocuFlow can test those capabilities against representative invoices and focus development on the review and export workflow. [Azure prebuilt invoice model](https://learn.microsoft.com/azure/ai-services/document-intelligence/prebuilt/invoice) · [Google Document AI Invoice Parser](https://cloud.google.com/document-ai/docs/processors-list#processor_invoice-parser)

### 2.2. Initial document type and potential expansion

**The MVP handles incoming supplier invoices.** Related document types include purchase orders (POs), receipts, bills, and delivery notes. Purchase order extraction and invoice-to-PO matching are potential extensions once the invoice workflow is stable.

1. Invoices have identifiable header fields and line items.
2. Extracting both gives the project enough technical depth to demonstrate its value.
3. The results can feed a spreadsheet or accounting system.
4. Approved invoice data provides a foundation for later purchase order matching.
5. A single document type limits the scope and makes quality easier to evaluate.

### 2.3. Pilot users

Recruit people who manually transcribe supplier invoices from PDFs or images into Excel or accounting software. The person doing the entry and their existing workflow define the pilot. The following groups are possible places to find those users.

| Group | Existing task | Potential value |
| --- | --- | --- |
| Small businesses | Staff enter supplier invoices by hand. | Reduce repeated typing. |
| Accounting firms | Bookkeepers process invoices from multiple clients. | Standardize the data and how it is reviewed. |
| Freelancers and agencies | People track expenses and incoming invoices. | Keep invoice data together and export it as CSV. |
| E-commerce sellers | Staff handle invoices from multiple suppliers. | Extract fields consistently and check them against the source. |

These are market hypotheses. The developer can use their own invoices for an initial trial when they match the workflow. A commercial pilot should establish how prospective users work and whether the product saves enough effort to justify adoption.

### 2.4. Competitive positioning

| Reference product | Relevant capability |
| --- | --- |
| Nanonets | Intelligent document processing and workflow automation |
| Rossum | Document processing for enterprise workflows |
| Veryfi | OCR and data extraction for invoices and receipts |
| Google Document AI | Document processing platform |
| Azure AI Document Intelligence | OCR and prebuilt extraction models |

DocuFlow's opportunity is a focused workflow that a small team can use with its existing tools. Users can upload an invoice, inspect flagged fields, correct mistakes beside the original, and export approved data. Clear CSV and JSON output and visible uncertainty matter more to this audience than infrastructure scale or support for many document types. Unreadable fields stay empty for review.

### 2.5. Commercial potential and risks

The commercial case depends on time saved in real document workflows. The pilot should answer these questions.

- How accurately does extraction handle the customer's own invoices, including line items?
- What does it cost to process one document?
- Will users entrust their financial documents to an external service?
- How much active work does manual entry require compared with reviewing, correcting, and producing an export usable in the destination tool?
- Which accounting software or import format does the customer need?

DocuFlow supplies extraction, normalization, basic consistency checks, and human review. Accounting, tax compliance, and legal verification of invoices fall outside the MVP's purpose.

## 3. Product scope

### 3.1. Required MVP features

| Area | Feature | Expected behavior |
| --- | --- | --- |
| Authentication | Register, sign in, and sign out | Users can manage access to their account. |
| Workspace | Basic workspace and membership | The backend isolates each workspace's data. |
| Upload | One PDF, JPG, or PNG | Check the file type and size. |
| Document management | Library, detail, and deletion | Users can find, inspect, and delete documents. |
| Extraction | OCR and invoice extraction | Capture header fields and line items. |
| Normalization | Canonical invoice schema | Map provider output to stable internal fields. |
| Validation | Field and business rules | Flag missing values and inconsistencies. |
| Human review | Edit and approve | A user corrects the extraction and explicitly approves it. |
| History | Processing and review history | Record extraction runs and user changes. |
| Export | CSV and JSON | Export approved data. |
| Dashboard | Basic summary | Show document counts and processing states. |

### 3.2. Candidates for later releases

- Batch upload.
- Duplicate detection.
- Vendor management.
- Purchase order extraction.
- Invoice-to-PO matching.
- Additional locales and currency formats.
- Email import.
- Custom extraction fields.
- Webhooks.
- Export templates.

### 3.3. Out of scope for the MVP

- Automated invoice payments.
- Automated tax filing or submission of tax reports.
- Advanced fraud detection.
- Custom OCR model training.
- Multi-agent AI.
- Mobile applications.
- Single sign-on and enterprise identity management.
- Microservices, Kubernetes, and Kafka.
- A vector database.
- Broad integrations with accounting systems.

### 3.4. Product principles

1. **Human approval.** AI proposes extracted values. A person decides which values are final.
2. **Source preservation.** Retain the original document and raw extraction result so the user can trace a value back to its source.
3. **Visible uncertainty.** Store unreadable values as `null` and flag them for review.
4. **Review before use.** Treat OCR output as provisional until an authorized user approves the invoice.
5. **Usable exports.** Make it straightforward to take approved data into another tool.
6. **A complete MVP first.** Expand the feature set once the core workflow is stable.

## 4. User journey and experience

### 4.1. Main user journey

```text
Register or sign in
  ↓
Create or select a workspace
  ↓
Open the document library
  ↓
Upload one invoice
  ↓
Document appears as QUEUED
  ↓
Worker extracts and validates data
  ↓
Document becomes NEEDS_REVIEW
  ↓
Open review and inspect the source
  ↓
Correct header fields and line items
  ↓
Approve the invoice
  ↓
Select approved invoices and export
```

### 4.2. Screens

#### A. Dashboard

Keep the summary compact. Show total documents, documents awaiting review, approved documents, failed documents, recent activity, and an upload action.

#### B. Upload

- Accept one file through drag and drop or a file picker.
- Show the file name, size, and type.
- Display file validation errors on the upload screen.
- Defer batch upload to a later release.

#### C. Document library

Suggested columns are file name, vendor, invoice number, invoice date, total amount, processing status, upload time, and review status. Support filtering by status, date range, and vendor, plus search by file name or invoice number.

#### D. Document review

The review screen has the highest UX priority. Keep the original invoice visible while the reviewer corrects fields and line items.

```text
+-----------------------------------------------------------------+
| Document name                              Status: NEEDS_REVIEW |
+-------------------------------+---------------------------------+
| PDF or image preview          | Invoice information             |
|                               | Vendor name and tax ID          |
| Highlighted source regions    | Invoice number and invoice date |
| when available                | Due date and currency           |
|                               | Subtotal, tax, and total        |
|                               |                                 |
|                               | Line items                      |
|                               | Description, quantity, price    |
|                               | Tax and line total              |
+-------------------------------+---------------------------------+
| Validation warnings           | Save changes        Approve     |
+-------------------------------+---------------------------------+
```

- Allow the user to edit fields and line items directly.
- Flag missing or invalid fields where the user can correct them.
- Show provider confidence when available and meaningful. Treat it as a review aid, since even a high-confidence value can be wrong.
- Keep the raw extraction available for investigation.
- Give authorized users an explicit approval action. All MVP invoices require human approval.

#### E. Processing details

Show the processing status, extraction provider, start and completion times, duration, retry count, and extraction run history. Show a plain-language error message on failure. Keep secrets, raw stack traces, and sensitive diagnostic data out of the UI.

#### F. Export

The user selects one or more approved invoices, chooses CSV or JSON, and receives an expiring download link. The MVP can generate small exports synchronously. Large exports can use a background job. Default exports include approved data only.

### 4.3. UX priorities

Investment follows the order below. Review deserves the most attention because the user must compare document evidence with extracted values and correct mistakes efficiently.

1. Review screen.
2. Upload flow.
3. Document library.
4. Processing feedback.
5. Export.
6. Dashboard.

## 5. Canonical data model

### 5.1. Principles

OCR providers return different payloads. DocuFlow maps each result into a stable internal invoice schema shared by the frontend, database, and exports. The first version covers common invoice fields, with room to add local tax fields when a specific use case requires them.

### 5.2. Example invoice

```json
{
  "invoice_number": "INV-2026-001",
  "vendor": {
    "name": "Example Supplier Ltd",
    "tax_id": "0123456789",
    "address": "Example address"
  },
  "customer": {
    "name": "Example Customer",
    "tax_id": null,
    "address": null
  },
  "invoice_date": "2026-11-20",
  "due_date": null,
  "currency": "VND",
  "subtotal": "1000000.00",
  "tax_amount": "100000.00",
  "total_amount": "1100000.00",
  "line_items": [
    {
      "description": "Product A",
      "quantity": "2",
      "unit_price": "500000.00",
      "tax_rate": "10.00",
      "line_total": "1000000.00"
    }
  ]
}
```

### 5.3. Field types and conventions

- Use ISO 8601 dates in `YYYY-MM-DD` format and UTC for timestamps.
- Represent money as decimal strings in the API and JSON exports and as `NUMERIC` in PostgreSQL. Use decimal arithmetic for monetary calculations.
- Store unreadable values as `null`.
- Use an ISO 4217 currency code when the currency can be identified.
- Store tax IDs as strings to preserve leading zeros.
- Use decimal quantities when the invoice allows fractional units.
- Store provider confidence as metadata separate from the business value.

### 5.4. Validation rules

- Compare `total_amount` with `subtotal + tax_amount` using a configurable rounding tolerance.
- Check that `invoice_date` parses as a date and that `due_date` is valid when present.
- Flag negative `quantity` or `unit_price` values for invoice types that disallow them.
- Compare `line_total` with quantity multiplied by unit price, accounting for discounts and taxes as defined by the invoice schema.
- Flag a missing invoice number or vendor name for review. The rest of the document can still be processed.

These checks assess data consistency. Legal validity and tax compliance require separate assessment.

## 6. System architecture

### 6.1. Modular monolith and background worker

Use a modular FastAPI application and a separate Python worker process. They share the invoice domain model and normalization logic. The web application calls the API over HTTPS. PostgreSQL holds business data, and private object storage holds original documents and exports.

```text
Next.js web UI
    |
    | HTTPS / REST
    v
FastAPI application
    |-- reads and writes workspace and invoice data --> PostgreSQL
    |-- stores original files and exports -----------> Private object storage
    |-- enqueues extraction jobs --------------------> Redis broker
                                                         |
                                                         v
                                                   Celery worker
                                                         |-- reads the source file from private storage
                                                         |-- calls Azure AI Document Intelligence
                                                         |-- calls OpenAI for optional normalization
                                                         +-- persists results and status in PostgreSQL
```

### 6.2. Why a modular monolith fits the MVP

One developer owns a small set of related business domains. Separate services would add deployments, network calls, monitoring, and debugging work before any traffic measurements justify independent scaling. Modules give each domain a clear boundary, and the worker already keeps long-running OCR outside the HTTP request. Revisit service boundaries if measured load, separate team ownership, or different deployment schedules require them.

### 6.3. Request lifecycle

The API acknowledges the upload once it has validated and stored the document and queued extraction. The frontend receives `202 Accepted` with a document ID and polls for status while the worker processes the job.

```text
Client → POST /documents → FastAPI
                              |
                              |-- Validate the file
                              |-- Store the original file
                              |-- Create the document record
                              |-- Enqueue the extraction job → Redis → Worker
                              +-- Return 202 Accepted and the document ID to the client

Worker → Load document → Create extraction run → Call OCR provider
       → Normalize response → Validate fields → Persist invoice data → Update status
```

Measure upload acknowledgement, time in the queue, and time spent at the OCR provider separately. For the user pilot, also compare active manual entry time with the active work needed to review, correct, and produce a usable export.

### 6.4. Module boundaries

| Module | Responsibility |
| --- | --- |
| `auth` | Registration, sign-in, and session or token handling |
| `workspace` | Workspaces and membership |
| `document` | File metadata, upload, download, and document lifecycle |
| `extraction` | Extraction runs, provider orchestration, and normalization |
| `invoice` | Invoice records and line items |
| `review` | Edits, approval, and review events |
| `export` | Generating and downloading exports |
| `infrastructure` | Database, object storage, OCR, and optional AI provider integrations |

Keep provider-specific code behind a small boundary so that business modules can work directly with the canonical model.

### 6.5. OCR provider adapter

Implement a single OCR provider behind a small interface. The application needs one adapter for the MVP. A plugin framework, provider registry, and additional mock adapters can wait for a demonstrated need.

```python
class InvoiceExtractionProvider:
    def extract_invoice(self, file_reference: str) -> ProviderExtractionResult:
        ...
```

## 7. Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Frontend | Next.js and TypeScript | Web application |
| UI | Tailwind CSS and shadcn/ui | Interface styling and components |
| Data fetching | TanStack Query | Server state and status polling |
| Backend | Python and FastAPI | REST API |
| Validation | Pydantic | Request and response schemas |
| ORM | SQLAlchemy | Database access |
| Migrations | Alembic | Database schema changes |
| Database | PostgreSQL | Business records |
| Queue | Redis | Job broker and cache where needed |
| Worker | Python and Celery | Background extraction |
| OCR | Azure AI Document Intelligence | Invoice extraction |
| Optional LLM | OpenAI API | Normalization in demonstrated ambiguous cases |
| Object storage | Cloudflare R2 or Amazon S3 | Private original documents and exports |
| Local object storage | MinIO | S3-compatible storage for development |
| Local environment | Docker Compose | Local services |
| End-to-end tests | Playwright | Browser workflow tests |
| Backend tests | pytest | Unit and integration tests |

### 7.1. Why Python for the backend?

Python offers libraries, SDKs, and examples for document processing, OCR, and AI integrations. FastAPI and Pydantic suit an API that handles structured invoice data. Keeping both the API and worker in Python also lets them share field types, validation, and provider mapping. TypeScript serves the web interface.

### 7.2. When to revisit the backend language

FastAPI and a Python worker are the MVP baseline. Reconsider Java with Spring Boot if the project's principal portfolio or integration goal specifically calls for Java. TypeScript with NestJS is another option if a concrete team or integration requirement justifies it. Pairing either alternative API with a Python worker introduces a second backend runtime, shared contracts across languages, and additional deployment work. A change should identify the requirement it serves and the ongoing cost it introduces.

### 7.3. Technology deferred until there is a need

| Technology | Rationale |
| --- | --- |
| Kafka | The MVP has one background processing workflow and no demonstrated event volume or independent consumers that require it. |
| Kubernetes | Docker Compose is sufficient for the local MVP services. |
| Elasticsearch | PostgreSQL can support the initial document library search. |
| MongoDB | PostgreSQL JSONB can hold the raw extraction payload. |
| GraphQL | REST covers the required operations. |
| WebSockets | Polling is adequate for job status updates. |
| Vector database | The MVP has no retrieval use case. |
| Custom OCR | Evaluate a commercial invoice extraction provider first. |

## 8. Database design

### 8.1. Entity relationships

```text
users 1 ----< workspace_members >---- 1 workspaces
                                            |
                                            | 1:N
                                            v
                                        documents
                                            |
                                            +---- 1:N ----- extraction_runs
                                            |
                                            +---- 1:0..1 -- invoices
                                            |                 |
                                            |                 +---- 1:N ---- invoice_line_items
                                            |
                                            +---- 1:N ----- review_events
```

### 8.2. Tables

#### `users`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `email` | `VARCHAR` | Unique |
| `password_hash` | `TEXT` | Password hash only |
| `created_at` | `TIMESTAMPTZ` | UTC |
| `updated_at` | `TIMESTAMPTZ` | UTC |

#### `workspaces`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `name` | `VARCHAR` | Workspace name |
| `owner_id` | `UUID` | Foreign key to `users` |
| `created_at` | `TIMESTAMPTZ` | UTC |

#### `workspace_members`

| Column | Type | Notes |
| --- | --- | --- |
| `workspace_id` | `UUID` | Foreign key to `workspaces` |
| `user_id` | `UUID` | Foreign key to `users` |
| `role` | `VARCHAR` | `OWNER` or `MEMBER` |
| `joined_at` | `TIMESTAMPTZ` | UTC |

A unique constraint on `(workspace_id, user_id)` enforces one membership per user per workspace.

#### `documents`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `workspace_id` | `UUID` | Workspace that owns the document and defines its tenant boundary |
| `uploaded_by` | `UUID` | Foreign key to `users` |
| `original_filename` | `VARCHAR` | Filename supplied by the user |
| `storage_key` | `TEXT` | Object storage key |
| `mime_type` | `VARCHAR` | Validated MIME type |
| `file_size` | `BIGINT` | Size in bytes |
| `checksum` | `VARCHAR` | Basis for duplicate detection |
| `status` | `VARCHAR` | Document state |
| `created_at` | `TIMESTAMPTZ` | UTC |
| `updated_at` | `TIMESTAMPTZ` | UTC |

#### `extraction_runs`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `document_id` | `UUID` | Foreign key to `documents` |
| `provider` | `VARCHAR` | Provider name |
| `status` | `VARCHAR` | `RUNNING`, `SUCCEEDED`, or `FAILED` |
| `raw_result` | `JSONB` | Original provider response |
| `normalized_result` | `JSONB` | Snapshot in the canonical schema |
| `error_details` | `JSONB` | Sanitized error information |
| `started_at` | `TIMESTAMPTZ` | UTC |
| `completed_at` | `TIMESTAMPTZ` | UTC |
| `duration_ms` | `BIGINT` | Processing duration in milliseconds |

Each retry creates a new extraction run and preserves the results from previous attempts.

#### `invoices`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `document_id` | `UUID` | Unique foreign key to `documents` |
| `invoice_number` | `VARCHAR` | Nullable |
| `vendor_name` | `VARCHAR` | Nullable |
| `vendor_tax_id` | `VARCHAR` | Nullable |
| `invoice_date` | `DATE` | Nullable |
| `due_date` | `DATE` | Nullable |
| `currency` | `CHAR(3)` | Nullable |
| `subtotal` | `NUMERIC(18,2)` | Nullable |
| `tax_amount` | `NUMERIC(18,2)` | Nullable |
| `total_amount` | `NUMERIC(18,2)` | Nullable |
| `review_status` | `VARCHAR` | `PENDING` or `APPROVED` |
| `field_confidence` | `JSONB` | Optional provider metadata |
| `created_at` | `TIMESTAMPTZ` | UTC |
| `updated_at` | `TIMESTAMPTZ` | UTC |

#### `invoice_line_items`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `invoice_id` | `UUID` | Foreign key to `invoices` |
| `line_number` | `INTEGER` | Display order |
| `description` | `TEXT` | Nullable |
| `quantity` | `NUMERIC(18,4)` | Nullable |
| `unit_price` | `NUMERIC(18,2)` | Nullable |
| `tax_rate` | `NUMERIC(8,4)` | Nullable |
| `line_total` | `NUMERIC(18,2)` | Nullable |

#### `review_events`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `UUID` | Primary key |
| `document_id` | `UUID` | Foreign key to `documents` |
| `user_id` | `UUID` | Foreign key to `users` |
| `action` | `VARCHAR` | `EDIT`, `APPROVE`, or `REOPEN` |
| `changes` | `JSONB` | Changed fields |
| `created_at` | `TIMESTAMPTZ` | UTC |

### 8.3. Design decisions

**Documents and invoices.** A document records a source file and its processing state. An invoice contains the business data extracted from that file. A document can exist without an invoice, including after a failed extraction. The MVP supports at most one invoice per document. Revisit that relationship if users need files containing multiple invoices.

**Selective use of JSONB.** Keep the raw provider response, normalized snapshot, confidence metadata, and review changes in JSONB. Use relational columns for fields that users routinely filter, sort, join, or export.

**Monetary amounts.** Use PostgreSQL `NUMERIC` and Python `Decimal` for money. Binary floating-point types such as `FLOAT` and `DOUBLE PRECISION` can introduce rounding errors.

### 8.4. Workspace isolation

Scope every document and invoice query to a workspace the authenticated user can access. Resolve access on the server through this relationship.

```text
authenticated user
    -> workspace membership
        -> document.workspace_id
```

Treat client-supplied document IDs, workspace IDs, user IDs, and ownership claims as inputs to the authorization check. The server verifies membership and ownership before granting access.

## 9. Document state machine and processing lifecycle

### 9.1. Proposed states

```text
UPLOADED
   |
   v
QUEUED
   |
   v
PROCESSING
   |
   +--------------------+
   |                    |
   v                    v
EXTRACTED             FAILED
   |                    |
   v                    | retry / requeue
NEEDS_REVIEW            v
   |                  QUEUED
   v
APPROVED
   |
   v
ARCHIVED
```

The MVP can combine `EXTRACTED` and `NEEDS_REVIEW` if there is no separate processing step between them. The backend validates each supported transition.

### 9.2. Processing rules

- Enqueue a document for the first time only while it is `UPLOADED`.
- Have the worker verify that a job is eligible to run.
- Create a new extraction run for each retry and preserve the raw result from every previous run.
- Protect user-approved invoice data from automatic overwrites.
- Require workspace authorization for approval.
- Recover from a worker crash by retrying within a bounded policy. Apply timeouts and a retry limit to every job.

### 9.3. Idempotency

Give each job a stable identifier and verify the document state before starting work. Use a transaction and appropriate uniqueness constraints when persisting results so repeated delivery cannot create duplicate invoices for one document. Record extraction runs separately to preserve the processing history.

## 10. REST API design

All paths below are relative to `/api/v1`.

### 10.1. Authentication and workspaces

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/me` | Get the current user |
| `GET` | `/workspaces` | List accessible workspaces |
| `POST` | `/workspaces` | Create a workspace |
| `GET` | `/workspaces/{workspace_id}` | Get workspace details |
| `GET` | `/workspaces/{workspace_id}/members` | List workspace members |

Implement one authentication mechanism end to end. The options are secure cookie-based sessions or access and refresh tokens.

### 10.2. Documents

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/documents` | Upload a document |
| `GET` | `/documents` | List documents |
| `GET` | `/documents/{document_id}` | Get document details |
| `GET` | `/documents/{document_id}/file` | Preview or download the file |
| `DELETE` | `/documents/{document_id}` | Delete a document |
| `POST` | `/documents/{document_id}/retry` | Retry extraction |

The proposed asynchronous upload flow returns `202 Accepted` with the document ID and `QUEUED` status. An API that defines upload as synchronous document creation could use `201 Created` with the same status. Document the chosen response consistently.

### 10.3. Extraction

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/documents/{document_id}/extraction` | Get the current extraction result |
| `GET` | `/documents/{document_id}/extraction-runs` | List extraction runs for a document |
| `GET` | `/extraction-runs/{run_id}` | Get a single run |

### 10.4. Invoices and review

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/invoices` | List invoices |
| `GET` | `/invoices/{invoice_id}` | Get invoice details |
| `PATCH` | `/invoices/{invoice_id}` | Edit invoice fields |
| `PUT` | `/invoices/{invoice_id}/line-items` | Replace or update line items |
| `POST` | `/invoices/{invoice_id}/approve` | Approve an invoice |

Document whether the line-item `PUT` replaces the entire collection or upserts individual rows by ID.

### 10.5. Exports

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/exports` | Create an export |
| `GET` | `/exports/{export_id}` | Get export details and status |
| `GET` | `/exports/{export_id}/download` | Download the export |

### 10.6. API conventions

- Use UUIDs for resource IDs, UTC for timestamps, and ISO 8601 for dates and times.
- Choose one pagination scheme across list endpoints, either `limit`/`offset` or cursor pagination.
- Maintain an allowlist of supported filter and sort fields.
- Use a consistent error response with `code`, `message`, and `details`. Keep stack traces out of client responses.
- Enforce workspace authorization on every endpoint that accesses workspace data.
- Limit request sizes.
- Support idempotency keys on operations that need protection against repeated submissions.
- Version the API under `/api/v1` from the first release.

Example error response

```json
{
  "code": "DOCUMENT_FILE_TOO_LARGE",
  "message": "The uploaded file exceeds the allowed size.",
  "details": {
    "max_size_bytes": 10485760
  }
}
```

## 11. AI and OCR processing strategy

### 11.1. Component responsibilities

The OCR provider reads PDFs and images, identifies the invoice structure, and extracts header fields and line items. Depending on the provider, it may also return confidence scores or bounding regions.

An optional LLM can normalize inconsistent values, help interpret ambiguous fields, or map extraction results to the canonical schema. Use the invoice extraction model as the primary reader when it fits the document type.

### 11.2. Processing pipeline

1. Validate the file.
2. Save the original file in object storage.
3. Create the document record.
4. Enqueue an extraction job.
5. Have the worker retrieve the file or a signed URL.
6. Call Azure AI Document Intelligence.
7. Save the raw provider response.
8. Map the result to the canonical invoice schema.
9. Normalize dates, currencies, and decimals.
10. Apply validation rules.
11. Persist the invoice and its line items.
12. Move the document to `NEEDS_REVIEW`.
13. Let the user correct and approve the invoice.

### 11.3. Handling missing and derived values

Use only evidence present in the source document or extraction result. Prompts and normalization logic must return `null` for unknown fields, including unsupported invoice numbers, tax IDs, dates, or totals. Record calculated values as derived and preserve the raw result and provenance so a reviewer can trace each extracted value.

### 11.4. Prompt injection in documents

Treat document content as untrusted input. A PDF may contain text such as “ignore previous instructions.” Pass document text in a separate data field and tell the model to analyze it as data. Restrict tool access so the model cannot invoke tools arbitrarily. Exclude secrets and unrelated data from prompts, validate output against the Pydantic schema, and keep extracted content out of execution paths.

### 11.5. Vietnamese invoices and language coverage

Evaluate Vietnamese invoices on representative documents before advertising support. A provider's general language coverage provides limited evidence about extraction quality for particular invoice layouts.

Include the following cases in the test corpus.

- Electronic invoices exported as PDFs.
- Scanned PDFs and phone photographs.
- Vietnamese text with diacritics.
- Numbers using different decimal and thousands separators.
- Tax identification numbers.
- Invoices with multiple line items.
- Multi-page invoices.

## 12. Testing strategy and quality evaluation

### 12.1. Unit tests with pytest

Cover behavior that can be exercised in isolation.

- File type and size validation.
- Checksum generation.
- Provider response mapping and canonical schema validation.
- Date and currency normalization and decimal parsing.
- Invoice business rules.
- Document state transitions and retry rules.
- Export formatting.
- Workspace authorization logic.

### 12.2. Integration tests

Exercise the components together at the points where they exchange data.

- FastAPI with PostgreSQL, SQLAlchemy persistence, and Alembic migrations.
- Upload and retrieval through the object storage adapter.
- The Redis broker and Celery worker.
- The OCR provider adapter.
- Persistence of changes made during review.
- Export file generation.

Use a mocked provider in routine test runs and a separate, controlled group of smoke tests for paid AI services.

### 12.3. End-to-end tests with Playwright

The primary browser test follows an invoice from registration to a verified download.

```text
Register
  -> Create a workspace
  -> Upload an invoice
  -> Wait for processing
  -> Open the review screen
  -> Edit a field
  -> Save changes
  -> Approve
  -> Export CSV
  -> Download and verify the file
```

Also cover invalid and oversized files, an OCR provider failure followed by a successful retry, access to a document by a user outside its workspace, and an attempt to export an unapproved invoice.

### 12.4. AI evaluation dataset

Build an initial internal evaluation set of approximately **50–100 invoices** with manually verified reference data. Include digital PDFs, scanned PDFs, and photographs in English and Vietnamese. Include multi-page invoices, invoices with many line items, and several low-quality documents. State the composition of the dataset when reporting results.

### 12.5. Metrics

| Metric | What it measures |
| --- | --- |
| Field exact match | Share of extracted field values that match the verified reference values exactly |
| Critical-field accuracy | Accuracy for vendor name, invoice number, invoice date, and total |
| Line-item accuracy | Accuracy of the values in individual invoice rows |
| Missing-field rate | Share of reference fields for which extraction returned no value |
| Review correction rate | Share of fields that reviewers had to correct |
| Processing latency | Time spent processing a document |
| Cost per document | Average cost to process one document |
| Failure rate | Share of documents that fail processing |

A possible initial internal target is **at least 90% exact match on critical fields in the selected evaluation set**. Publish the dataset conditions alongside the result and limit accuracy claims to the conditions tested.

## 13. Security, privacy, and reliability

### 13.1. File security

- Allow only the required file types and verify their actual content and MIME type independently of the filename extension.
- Enforce file size limits.
- Generate random storage keys independently of user-supplied filenames.
- Store documents in a private bucket and grant temporary access through expiring signed URLs.
- Consider malware scanning before expanding to real customers.

### 13.2. Authentication and authorization

- Hash passwords with an appropriate password-hashing algorithm and exclude tokens and passwords from logs.
- Verify workspace membership and roles on the server.
- Authorize every read, edit, deletion, download, and export against the resource and workspace. A client-supplied resource ID identifies the requested object but does not establish access rights.

### 13.3. Data privacy

Invoices may contain names, addresses, tax IDs, and financial data.

- Redact sensitive log fields and avoid logging entire documents or raw OCR payloads.
- Define retention and deletion policies, including how to delete both stored files and metadata upon request.
- Review the OCR and LLM providers' data processing terms.
- Require authorization before using customer documents in training datasets.

### 13.4. Reliability

- Apply timeouts to OCR and LLM requests.
- Use bounded retries with backoff for transient failures. Treat persistent validation failures as terminal.
- Make worker operations idempotent and monitor for stuck jobs.
- Store error codes that distinguish failure categories.
- Provide health checks for the API and the worker.
- Use structured logs and enforce usage and cost limits per workspace.

## 14. Deployment architecture

### 14.1. Deployment options

| Component | Option |
| --- | --- |
| Frontend | Vercel |
| FastAPI | Render or a virtual private server (VPS) |
| Celery worker | Render Background Worker or Docker on a VPS |
| PostgreSQL | Neon, Render PostgreSQL, or another managed PostgreSQL service |
| Redis | Managed Redis or Redis on a VPS |
| Object storage | Cloudflare R2 or Amazon S3 |
| OCR | Azure AI Document Intelligence |
| LLM | OpenAI API, if needed |

The API and worker can run in separate Docker containers on a single VPS with Docker Compose. Managed database and object storage services can reduce the operational workload.

### 14.2. Operating requirements

- Run the Celery worker as a long-lived background process.
- Store uploaded originals and export files in durable object storage. Hosting platforms may discard their local filesystems between runs.
- Back up the database.
- Use private networking or restrict access to PostgreSQL and Redis.
- Supply secrets through the environment or a secret manager.
- Maintain a staging environment or, at minimum, a test environment separate from production.

### 14.3. Cost control

Costs include OCR charges per page or document, LLM token usage, file storage, PostgreSQL, Redis, API and worker hosting, and network egress.

- Limit file size, page count, and the number of documents processed per workspace.
- Call the optional LLM only when the OCR result needs additional processing.
- Save manual field edits without repeating OCR.
- Cache results where reuse is appropriate.
- Track cost per document, enforce quotas, and surface usage on an internal dashboard.
- Bound the number of documents accepted in a batch.

## 15. Monorepo structure

The following layout shows where code and supporting material can live as each milestone adds them.

```text
docuflow/
├── apps/
│   ├── web/
│   │   ├── app/
│   │   ├── components/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── documents/
│   │   │   ├── invoices/
│   │   │   ├── review/
│   │   │   └── exports/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── tests/
│   │
│   └── api/
│       ├── app/
│       │   ├── api/
│       │   │   └── v1/
│       │   ├── core/
│       │   ├── modules/
│       │   │   ├── auth/
│       │   │   ├── workspace/
│       │   │   ├── document/
│       │   │   ├── extraction/
│       │   │   ├── invoice/
│       │   │   ├── review/
│       │   │   └── export/
│       │   ├── infrastructure/
│       │   │   ├── database/
│       │   │   ├── storage/
│       │   │   ├── ocr/
│       │   │   └── ai/
│       │   ├── workers/
│       │   └── main.py
│       ├── alembic/
│       ├── tests/
│       ├── pyproject.toml
│       └── Dockerfile
│
├── infrastructure/
│   └── docker/
│       └── docker-compose.yml
│
├── docs/
│   ├── blueprint/
│   │   └── docuflow-blueprint.md
│   ├── feature-checklist.md
│   ├── architecture.md
│   ├── api.md
│   ├── database.md
│   └── decisions/
│
├── .env.example
├── .gitignore
└── README.md
```

Create directories as the code or documentation that belongs in them is added.

## 16. Development roadmap

Each milestone delivers a working part of the product with observable acceptance criteria. The [feature checklist](../feature-checklist.md) tracks progress against these milestones.

### M0 — Foundation

Set up a minimal development environment.

**Tasks**

- Create the monorepo, Next.js app, and FastAPI app.
- Run PostgreSQL with Docker Compose. Configure SQLAlchemy and Alembic.
- Add environment configuration, a health endpoint, and basic smoke tests.

**Acceptance criteria**

- The web app and API run locally.
- The API connects to PostgreSQL and a developer can apply the migrations.
- The health endpoint returns the expected status.
- A developer can follow the setup instructions in the README.

Authentication, OCR, and the business workflow begin in later milestones.

### M1 — Authentication and workspaces

**Tasks**

- Implement a user model, password hashing, registration, login, and logout.
- Add authentication middleware or a FastAPI dependency and a current-user endpoint.
- Implement workspaces, memberships, and authorization tests.

**Acceptance criteria**

- A user can register, sign in, and create a workspace.
- Users can access only the workspaces they have permission to use.
- Tests cover unauthorized access.

### M2 — Document upload and library

**Tasks**

- Implement the upload endpoint, file validation, and checksum calculation.
- Add the object storage adapter and persist document metadata.
- Implement document list and detail views, secure preview and download, and deletion.

**Acceptance criteria**

- A user can upload a valid PDF, JPG, or PNG.
- Private object storage holds the original and PostgreSQL holds its metadata.
- A user can view documents in their own workspace.
- The API rejects unsupported formats and oversized files.

### M3 — OCR and invoice extraction

**Tasks**

- Integrate the Azure provider and define the provider response schema.
- Persist extraction runs and their raw results.
- Map invoice headers and line items to the canonical schema.
- Normalize dates, decimal values, and currencies, then apply validation rules.

**Acceptance criteria**

- The integration can submit an invoice PDF to the provider.
- The mapper produces a canonical invoice with the header fields and line items returned by the provider.
- The raw response remains available for inspection.
- Unreadable values remain `null`, and missing or uncertain fields are flagged for review.
- Tests cover mapping and normalization.

### M4 — Background processing

**Tasks**

- Set up Redis, the Celery worker, and job submission.
- Implement state transitions, retries, timeouts, idempotency, and processing history.

**Acceptance criteria**

- The upload endpoint promptly returns a document ID while OCR runs in the background.
- The worker executes the job and the frontend can retrieve its status.
- Retrying creates a new extraction run.
- The API remains available after a job fails.
- Repeated execution of a job leaves one invoice for the document.

### M5 — Human review

**Tasks**

- Implement the invoice detail endpoint and review screen.
- Support editing and saving header fields and line items.
- Surface validation warnings and implement approval and review event history.

**Acceptance criteria**

- A user can view the original file and extracted data together.
- Edits to header fields and line items persist and receive validation feedback.
- Only authorized users can approve an invoice.
- Review history records the changes.

### M6 — Export and dashboard

**Tasks**

- Add invoice list filters and a basic dashboard.
- Implement CSV and JSON export, export downloads, and authorization.

**Acceptance criteria**

- A user can filter invoices and export approved data.
- Common spreadsheet applications can open the CSV.
- The JSON output follows the documented schema.
- Export authorization rejects attempts to access another workspace's data.

### M7 — Hardening and deployment

**Tasks**

- Run unit, integration, and end-to-end tests, build an AI evaluation corpus, and review security.
- Implement structured logging, error handling, and usage limits.
- Deploy the application, prepare a demo dataset, and document setup, architecture, and deployment.

**Acceptance criteria**

- The core workflow runs end to end in the deployed environment.
- The repository is free of secrets and tests verify workspace isolation.
- A new developer can follow the setup and deployment instructions and reproduce the demo.
- Published quality metrics describe the evaluation conditions and known limitations.

## 17. MVP definition of done

The MVP is complete when all of the following outcomes have been demonstrated. Record completion in the [feature checklist](../feature-checklist.md), the single progress tracker in this repository.

- A user can register, sign in, create a workspace, and select it. The backend enforces workspace isolation.
- A valid PDF, JPG, or PNG can be uploaded. The original is private and its document metadata persists.
- Background extraction captures invoice headers and line items when present. The raw extraction result is retained.
- Canonical data passes schema validation, and missing or invalid fields are flagged for review.
- An authorized user can edit headers and line items and approve the invoice. Review history records changes, and extraction retries preserve run history.
- The user can export approved invoice data as CSV and as JSON.
- Unit and integration tests cover the critical logic. An end-to-end test exercises the main user journey.
- A demo deployment is available. The README and architecture documentation give another developer enough information to run the product.

Post-MVP features have separate acceptance decisions.

## 18. AI-assisted development and code review

### 18.1. Working on a task

1. Write the goal and acceptance criteria in the Jira work item.
2. Ask the AI to inspect the existing code and propose a plan.
3. Review the plan before authorizing changes.
4. Divide the work into small changes.
5. Implement one vertical slice at a time.
6. Run the relevant tests and inspect the diff.
7. Review security, the data model, and error handling.
8. Commit the slice when it meets its acceptance criteria.
9. Update the blueprint when an architectural decision changes and update the feature checklist in the same PR as the feature.

### 18.2. Scope of AI prompts

The following requests leave scope and acceptance criteria open.

- “Build the entire SaaS app.”
- “Make the architecture enterprise-grade.”
- “Add all best practices.”
- “Use microservices because it will scale.”
- “Implement every feature in the roadmap.”

Broad requests can introduce abstractions, configuration, and dependencies before the project has a use for them. Name the milestone, the expected outcome, and how to verify it.

### 18.3. Example prompt for M0

```text
You are working on DocuFlow, an invoice-first AI document processing application.

Current milestone: M0 — Foundation only.

Create a minimal monorepo foundation with the following components.

- Next.js and TypeScript frontend
- FastAPI backend
- PostgreSQL
- SQLAlchemy
- Alembic migrations
- Docker Compose for local development
- API health endpoint
- Basic smoke tests
- .env.example and setup documentation

Constraints

- This is a solo-developer MVP. Prefer the simplest maintainable implementation.
- Keep the architecture within the modular monolith described in the blueprint.
- Leave Kafka, Kubernetes, Elasticsearch, MongoDB, GraphQL, WebSockets, and complex plugin infrastructure outside M0.
- Defer authentication, OCR, invoice extraction, background jobs, and business features to their own milestones.
- Introduce abstractions only for current use cases and surface proposed scope changes for review.

Process

1. Inspect the existing repository.
2. Explain the proposed file structure and implementation plan.
3. Wait for approval before making broad changes.
4. Implement M0 only.
5. Run the relevant tests and report their actual results.
6. Summarize the changed files, commands, limitations, and the smallest next milestone.

Report a test as passing only after running it successfully.
```

### 18.4. Reviewing an AI-assisted change

- Does the diff stay within the agreed scope?
- What requires each new dependency?
- What current use case justifies each new abstraction?
- Does the implementation handle errors and boundary cases?
- Do the tests cover the new logic?
- Could the change expose secrets or sensitive data?
- Does the backend enforce authorization?
- Does a schema change include a corresponding migration?
- Can the developer explain each major component?

The developer owns the architecture, data, security, and quality decisions throughout the AI-assisted workflow.

### 18.5. Git, Jira, and pull requests

Track work in the **DocuFlow** Jira project (key `DFL`). Keep `main` stable. Use one short-lived branch and one pull request for a small, reviewable goal associated with a Jira work item. Record the expected behavior and acceptance criteria on that item. Write branch descriptions, commit subjects, and PR titles in English. The key `DFL-123` below is fictional and illustrates the format.

| Item | Convention | Example |
| --- | --- | --- |
| First commit | `[DFL-0] <Capitalized English summary>` for repository initialization | `[DFL-0] Preserve the original project blueprint` |
| Branch | `<type>/<KEY>-<short-description>` with the assigned uppercase Jira key and a lowercase, hyphenated description | `feature/DFL-123-invoice-upload` or `docs/DFL-5-blueprint-checklist` |
| Topic-branch commit | `type(scope): summary`. The scope must name the affected component or area. Describe one change and omit the Jira key from the subject. | `docs(workflow): document Jira-first PR titles` |
| PR title | `[JIRA-KEY] Capitalized English summary` describing the complete change | `[DFL-5] Standardize the blueprint and add the feature checklist` |
| Squash commit on `main` | Use the reviewed PR title verbatim as the commit subject | `[DFL-5] Standardize the blueprint and add the feature checklist` |

Use `feature/` as the branch prefix for a feature and `feat` as its Conventional Commit type. Other branch prefixes reflect the change, such as `fix/`, `docs/`, `test/`, or `refactor/`. The initial commit uses the reserved bootstrap marker `[DFL-0]`. For subsequent work, copy the assigned key from Jira. PR labels can help filter work by area or type. Reserve Git tags for releases such as `v0.1.0`. [Repository instructions](../../AGENTS.md) · [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

1. Start the branch from `main`. Include the assigned Jira key in the branch name and PR title.
2. Self-review the diff, run the relevant checks, push the branch, and open the PR against `main`. In the description, link the Jira item, explain why the change is needed and what it does, and report the checks run and their actual results.
3. Update the affected entries in the feature checklist in the same PR. Mark a feature complete when its acceptance criteria have been verified.
4. Address review comments and repeat affected checks. The project owner reviews the result, approves it, and decides when to squash merge.

Automatic linking requires the GitHub repository to be connected to the Jira site. During review, open the work item's **Development** section to verify the linked branch and PR. Jira links an individual commit when its message contains the work item key. After merging, verify the squash commit there using the key in its subject. [Connect GitHub Cloud to Jira](https://support.atlassian.com/jira-cloud-administration/docs/integrate-with-github/) · [Reference Jira work items from development tools](https://support.atlassian.com/jira-software-cloud/docs/reference-issues-in-your-development-work/)

## 19. Key risks and mitigation

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Poor OCR on real invoices | Incorrect data and more manual corrections | Build an evaluation corpus early. |
| High OCR or LLM costs | Unsustainable processing costs | Track cost per document and enforce quotas. |
| Scope creep | An unfinished MVP | Keep the scope focused on incoming invoices. |
| Fabricated LLM values | Incorrect financial data | Preserve unknowns as `null`, validate data, and require human review. |
| File security or privacy failure | Data exposure | Use private storage, signed URLs, and authorization checks. |
| Duplicate worker retries | Duplicate records | Make jobs idempotent and enforce unique constraints. |
| Overengineering | Excessive operational work | Use a modular monolith with one OCR provider. |
| Difficult deployments | An unreliable demo | Use Docker Compose and deploy early. |
| Lack of users | Unverified product value | Interview people who enter invoices and observe them testing the workflow. |

## 20. Product validation before expansion

1. Recruit three to five people who regularly re-enter incoming supplier invoices from PDFs or images into a spreadsheet or accounting software.
2. Ask how the invoices arrive and which source formats, including structured files such as XML, are available to them.
3. Identify the destination for the data and ask to see the spreadsheet columns or import format they use.
4. Ask which fields they enter, whether they need each line item, and which values they commonly correct.
5. Record how many documents they process per week or month.
6. Observe an actual entry and handoff when possible.
7. Let them upload a small set of representative documents they have permission to use.
8. Measure elapsed time from upload to approval and active time spent reviewing, correcting, and getting the data into the destination tool.
9. Compare time and errors against manual entry on the same documents. Check that the exported data is usable in the destination.
10. Add purchase order matching, email import, or accounting integrations when the evidence shows demand.

Use sample data or documents with sensitive details removed. Obtain permission before using another person's invoices.

## 21. Decisions to keep stable during the MVP

| Decision | MVP approach | Revisit when |
| --- | --- | --- |
| Product niche | Incoming invoices first | Users show demand for another document type. |
| Architecture | Modular monolith and background worker | Independent scaling or ownership requires a different boundary. |
| API | REST | A specific use case warrants a different interface. |
| Database | PostgreSQL | The actual workload demonstrates a need for another database. |
| Queue | Redis and Celery | Messaging requirements become more complex. |
| OCR | Start with one provider | Evaluation shows inadequate quality or unacceptable cost. |
| LLM | Optional normalization | A concrete normalization case demonstrates value. |
| Storage | S3-compatible object storage | New compliance or scale requirements arise. |
| Status updates | Polling | Polling no longer meets the user's needs. |
| Deployment | Vercel for the web app, with hosting for the API and worker | Traffic or operational requirements change. |

Use observed needs to revisit these choices. Keep each implementation decision proportionate to the current workload.

## 22. Recommended implementation order

### Product and workflow

DocuFlow turns incoming invoices into structured data that a person can check, approve, and use.

```text
Upload one invoice PDF
  -> Extract invoice data
  -> Normalize to the canonical schema
  -> Validate
  -> Review and correct
  -> Approve
  -> Export CSV or JSON
```

### Architecture

- Next.js frontend.
- FastAPI modular monolith.
- PostgreSQL database.
- Redis broker and Celery worker.
- Private object storage.
- Azure AI Document Intelligence for invoice extraction.
- Optional OpenAI API for normalization cases that justify it.

### Early OCR feasibility check

Use a small set of representative invoices with permission to verify extraction quality before investing in the full integration. For the smallest working example, follow these steps.

1. Upload one invoice PDF.
2. Store the file.
3. Submit it to the OCR provider.
4. Retrieve the JSON result.
5. Map the response to the canonical invoice schema.
6. Display the result on a simple page.

Check the invoice number, monetary amounts, and individual line items against the original. Use the result to inform provider selection and the M3 mapping work. Develop the production slices in the M0–M7 order, adding database persistence, background processing, review, approval, and export at their respective milestones. The full dashboard, enterprise tenancy features, and an exhaustive database schema can wait until the workflow warrants them.

## 23. References

- [Azure AI Document Intelligence invoice model](https://learn.microsoft.com/azure/ai-services/document-intelligence/prebuilt/invoice)
- [Azure AI Document Intelligence documentation](https://learn.microsoft.com/azure/ai-services/document-intelligence/)
- [Google Document AI processor list](https://cloud.google.com/document-ai/docs/processors-list)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy documentation](https://docs.sqlalchemy.org/)
- [Alembic documentation](https://alembic.sqlalchemy.org/)
- [Celery documentation](https://docs.celeryq.dev/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [Next.js documentation](https://nextjs.org/docs)
- [Playwright documentation](https://playwright.dev/docs/intro)
- [Cloudflare R2 documentation](https://developers.cloudflare.com/r2/)
