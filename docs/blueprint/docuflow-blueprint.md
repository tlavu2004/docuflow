# DocuFlow --- Product & Technical Blueprint

> **Phiên bản:** 1.0\
> **Loại sản phẩm:** AI document processing SaaS\
> **Phạm vi khởi đầu:** Invoice-first (xử lý hóa đơn đầu vào)\
> **Mô hình phát triển:** Solo developer, vibe coding có kiểm soát\
> **Định hướng:** Cân bằng giữa giá trị portfolio, khả năng triển khai
> thực tế và tiềm năng thương mại

------------------------------------------------------------------------

## 1. Executive summary

**DocuFlow** là ứng dụng xử lý hóa đơn bằng AI. Người dùng tải lên hóa
đơn ở dạng PDF hoặc ảnh; hệ thống trích xuất thông tin hóa đơn và các
dòng hàng, chuẩn hóa dữ liệu, kiểm tra các quy tắc cơ bản, cho phép
người dùng rà soát/chỉnh sửa, sau đó xuất dữ liệu sang CSV hoặc JSON.

Luồng giá trị cốt lõi:

``` text
Upload document
      |
      v
Store original file
      |
      v
Queue extraction job
      |
      v
OCR / document understanding
      |
      v
Normalize structured data
      |
      v
Validate fields and business rules
      |
      v
Human review and correction
      |
      v
Approve
      |
      v
Export CSV / JSON
```

### Quyết định sản phẩm

Không định vị DocuFlow đơn thuần là "AI đọc PDF". Sản phẩm tập trung vào
việc biến hóa đơn thành **dữ liệu tài chính có cấu trúc, có thể kiểm
tra, chỉnh sửa và xuất ra để sử dụng tiếp**.

### MVP phải chứng minh được điều gì?

Một người dùng có thể:

1.  Đăng nhập và làm việc trong workspace.
2.  Tải lên một hóa đơn PDF hoặc ảnh.
3.  Theo dõi trạng thái xử lý.
4.  Xem các trường dữ liệu được trích xuất, bao gồm line items.
5.  Nhận biết trường nào thiếu hoặc cần kiểm tra.
6.  Chỉnh sửa dữ liệu sai.
7.  Phê duyệt hóa đơn.
8.  Xuất dữ liệu đã duyệt sang CSV hoặc JSON.

**Nguyên tắc:** MVP chạy được một luồng nghiệp vụ hoàn chỉnh quan trọng
hơn việc có thật nhiều tính năng AI hoặc kiến trúc phức tạp.

------------------------------------------------------------------------

## 2. Market opportunity và lựa chọn niche

### 2.1. Vì sao chọn document processing?

Nhiều doanh nghiệp vẫn nhận dữ liệu nghiệp vụ dưới dạng tài liệu không
có cấu trúc: PDF, ảnh scan, email đính kèm và biểu mẫu. Nhân viên phải
đọc tài liệu, nhập lại dữ liệu vào spreadsheet hoặc phần mềm kế toán,
rồi kiểm tra sai sót.

Đây là một quy trình có đặc điểm phù hợp với tự động hóa:

-   Công việc lặp lại và có thể đo lường.
-   Đầu vào là tài liệu, đầu ra thường là dữ liệu có cấu trúc.
-   Sai sót có chi phí thực tế.
-   Con người vẫn cần kiểm tra những trường có độ tin cậy thấp.
-   Kết quả có thể tích hợp vào quy trình hiện tại qua CSV, Excel hoặc
    API.

OCR và document AI đã là nhóm công nghệ thương mại trưởng thành. Azure
AI Document Intelligence cung cấp các mô hình dựng sẵn để trích xuất
trường dữ liệu hóa đơn và line items; Google Document AI Invoice Parser
cũng hỗ trợ trích xuất thông tin header và từng dòng hàng. Điều này cho
thấy bài toán có nhu cầu và có nền tảng kỹ thuật sẵn có; đồng thời cũng
có nghĩa DocuFlow không nên cố cạnh tranh bằng cách tự xây OCR engine
ngay từ đầu.

Tham khảo: - Microsoft Azure prebuilt invoice model:
https://learn.microsoft.com/azure/ai-services/document-intelligence/prebuilt/invoice -
Google Document AI Invoice Parser:
https://cloud.google.com/document-ai/docs/processors-list#processor_invoice-parser

### 2.2. Niche được chọn: Invoice & Purchase Order Processing

Có thể xử lý nhiều loại tài liệu:

-   Invoices --- hóa đơn.
-   Purchase Orders (PO) --- đơn đặt hàng.
-   Receipts --- biên lai.
-   Bills --- hóa đơn thanh toán.
-   Delivery Notes --- phiếu giao hàng.

Tuy nhiên, **MVP chỉ tập trung vào invoice**. Không triển khai đồng thời
tất cả các loại tài liệu.

Lý do:

1.  Hóa đơn có cấu trúc dữ liệu tương đối rõ.
2.  Header fields và line items tạo thành một bài toán đủ sâu để thể
    hiện kỹ thuật.
3.  Kết quả có thể xuất sang spreadsheet hoặc hệ thống kế toán.
4.  Có thể mở rộng hợp lý sang PO matching sau khi invoice workflow ổn
    định.
5.  Niche hẹp giúp giới hạn scope và dễ đánh giá chất lượng.

### 2.3. Khách hàng mục tiêu ban đầu

  -----------------------------------------------------------------------
  Nhóm                    Vấn đề                  Giá trị DocuFlow
  ----------------------- ----------------------- -----------------------
  Small businesses        Nhập dữ liệu hóa đơn    Giảm thao tác nhập liệu
                          thủ công                

  Accounting firms        Xử lý nhiều hóa đơn từ  Chuẩn hóa dữ liệu và
                          nhiều khách hàng        review

  Freelancers / agencies  Theo dõi chi phí và hóa Tập trung dữ liệu, xuất
                          đơn                     CSV

  E-commerce sellers      Nhận hóa đơn từ nhiều   Trích xuất và đối chiếu
                          nhà cung cấp            thông tin
  -----------------------------------------------------------------------

Đây là giả thuyết thị trường cần được kiểm chứng, không phải kết luận
rằng mọi nhóm trên chắc chắn sẽ trả tiền.

### 2.4. Đối thủ và vị trí cạnh tranh

Một số sản phẩm/dịch vụ tham chiếu:

-   **Nanonets:** intelligent document processing và workflow
    automation.
-   **Rossum:** document processing cho quy trình doanh nghiệp.
-   **Veryfi:** OCR và data extraction, có định hướng hóa đơn/biên lai.
-   **Google Document AI:** nền tảng document processing.
-   **Azure AI Document Intelligence:** OCR và mô hình trích xuất tài
    liệu dựng sẵn.

Không nên cạnh tranh trực tiếp với các nền tảng lớn về chất lượng OCR
tổng quát, quy mô hạ tầng hoặc số lượng loại tài liệu hỗ trợ.

**Vị trí khả thi cho một sản phẩm nhỏ:**

-   Invoice-first, không cố hỗ trợ mọi loại tài liệu.
-   Trải nghiệm review rõ ràng, dễ sửa.
-   Workflow đơn giản: upload → extract → validate → review → export.
-   Dễ sử dụng cho nhóm nhỏ.
-   Export CSV/JSON tốt.
-   Minh bạch về trường không chắc chắn thay vì tự động điền dữ liệu
    thiếu.

### 2.5. Tiềm năng thương mại và rủi ro

Tiềm năng thương mại đến từ việc tiết kiệm thời gian xử lý chứng từ. Tuy
nhiên, sản phẩm phải giải quyết được các câu hỏi:

-   Độ chính xác có đủ tốt với tài liệu thực tế của khách hàng không?
-   Chi phí xử lý mỗi tài liệu là bao nhiêu?
-   Người dùng có sẵn sàng tải tài liệu tài chính lên dịch vụ bên ngoài
    không?
-   Quy trình review có nhanh hơn nhập liệu thủ công không?
-   Có cần tích hợp với phần mềm kế toán hiện tại không?

Không nên tuyên bố DocuFlow là hệ thống kế toán, hệ thống tuân thủ thuế
hoặc công cụ xác minh tính hợp pháp của hóa đơn. MVP chỉ trích xuất,
chuẩn hóa, kiểm tra logic cơ bản và hỗ trợ người dùng review.

------------------------------------------------------------------------

## 3. Product scope

### 3.1. MVP --- bắt buộc

  -----------------------------------------------------------------------
  Nhóm                    Chức năng               Mô tả
  ----------------------- ----------------------- -----------------------
  Authentication          Register / Login /      Tài khoản người dùng
                          Logout                  

  Workspace               Workspace cơ bản        Phân vùng dữ liệu

  Upload                  Upload PDF/JPG/PNG      Kiểm tra loại file và
                                                  dung lượng

  Document management     List / detail / delete  Quản lý tài liệu

  Extraction              OCR + invoice           Trích xuất header và
                          extraction              line items

  Normalization           Canonical schema        Chuẩn hóa kết quả về
                                                  schema nội bộ

  Validation              Field và business       Phát hiện thiếu/sai
                          validation              logic

  Human review            Edit / approve          Người dùng sửa và duyệt

  History                 Processing và review    Theo dõi lần chạy và
                          history                 thay đổi

  Export                  CSV / JSON              Xuất dữ liệu đã duyệt

  Dashboard               Summary cơ bản          Số lượng tài liệu và
                                                  trạng thái
  -----------------------------------------------------------------------

### 3.2. Nên làm sau MVP

-   Batch upload.
-   Duplicate detection.
-   Vendor management.
-   Purchase Order extraction.
-   Invoice--PO matching.
-   Hỗ trợ thêm locale và định dạng tiền tệ.
-   Email import.
-   Custom extraction fields.
-   Webhooks.
-   Export templates.

### 3.3. Chưa làm

-   Tự động thanh toán hóa đơn.
-   Tự động khai thuế hoặc nộp báo cáo thuế.
-   Fraud detection nâng cao.
-   Custom OCR model training.
-   Multi-agent AI.
-   Mobile application.
-   SSO và enterprise identity management.
-   Microservices.
-   Kubernetes.
-   Kafka.
-   Vector database.
-   Tích hợp hàng loạt hệ thống kế toán ngay từ đầu.

### 3.4. Product principles

1.  **Human-in-the-loop:** AI hỗ trợ trích xuất, con người quyết định dữ
    liệu cuối cùng.
2.  **Preserve source:** Luôn giữ file gốc và raw extraction result.
3.  **No fabricated values:** Không tự bịa dữ liệu khi trường không đọc
    được.
4.  **Review before trust:** Không coi kết quả OCR là dữ liệu đã được
    xác nhận.
5.  **Export first:** Kết quả phải dễ lấy ra và sử dụng trong công cụ
    khác.
6.  **MVP before expansion:** Chỉ thêm tính năng khi luồng chính hoạt
    động ổn định.

------------------------------------------------------------------------

## 4. Core user journey và UX

### 4.1. Luồng người dùng chính

``` text
Register / Login
       |
       v
Create or select workspace
       |
       v
Open document library
       |
       v
Upload invoice
       |
       v
Document appears as QUEUED
       |
       v
Background extraction
       |
       v
Document becomes NEEDS_REVIEW
       |
       v
Open review screen
       |
       v
Inspect / edit fields and line items
       |
       v
Approve invoice
       |
       v
Select documents and export
```

### 4.2. Các màn hình

#### A. Dashboard

Hiển thị:

-   Total documents.
-   Documents awaiting review.
-   Approved documents.
-   Failed documents.
-   Recent activity.
-   Nút upload.

Không cần dashboard quá phức tạp. Đây không phải màn hình tạo ra giá trị
kỹ thuật lớn nhất.

#### B. Upload

-   Drag-and-drop.
-   File picker.
-   Hiển thị tên file, dung lượng, loại file.
-   Hiển thị lỗi validation ngay tại giao diện.
-   Hỗ trợ một file trước; batch upload có thể bổ sung sau.

#### C. Document Library

Các cột gợi ý:

-   Filename.
-   Vendor.
-   Invoice number.
-   Invoice date.
-   Total amount.
-   Processing status.
-   Uploaded at.
-   Review status.

Bộ lọc:

-   Status.
-   Date range.
-   Vendor.
-   Search theo filename hoặc invoice number.

#### D. Document Review --- màn hình quan trọng nhất

Layout đề xuất:

``` text
+---------------------------------------------------------------+
| Document name                           Status: NEEDS_REVIEW  |
+--------------------------------+------------------------------+
|                                | Invoice information          |
|                                |                              |
|       PDF / image preview     | Vendor name                  |
|                                | Vendor tax ID                |
|       Highlighted regions     | Invoice number               |
|       where supported         | Invoice date                 |
|                                | Due date                     |
|                                | Currency                     |
|                                | Subtotal / Tax / Total       |
|                                |                              |
|                                | Line items                   |
|                                | Description / Qty / Price    |
|                                | Tax / Line total             |
+--------------------------------+------------------------------+
| Validation warnings           | Save changes | Approve        |
+---------------------------------------------------------------+
```

Yêu cầu UX:

-   Cho phép chỉnh sửa field trực tiếp.
-   Hiển thị cảnh báo trường thiếu hoặc không hợp lệ.
-   Có thể hiển thị confidence nếu provider trả về dữ liệu phù hợp.
-   Không dùng confidence score như một bảo đảm chính xác.
-   Giữ raw extraction để có thể kiểm tra khi cần.
-   Có thao tác approve rõ ràng.
-   Tránh tự động approve tài liệu ở MVP.

#### E. Processing details

Hiển thị:

-   Processing status.
-   Extraction provider.
-   Started/completed time.
-   Duration.
-   Retry count.
-   Error message thân thiện.
-   Danh sách extraction runs.

Không hiển thị secret, raw stack trace hoặc dữ liệu nhạy cảm trong UI.

#### F. Export

-   Chọn một hoặc nhiều invoice đã approve.
-   Chọn CSV hoặc JSON.
-   Tạo export job nếu file lớn; MVP có thể tạo đồng bộ với số lượng
    nhỏ.
-   Cung cấp download link có thời hạn.
-   Không export dữ liệu chưa được approve mặc định.

### 4.3. UX priority

Thứ tự ưu tiên:

1.  Review screen.
2.  Upload flow.
3.  Document library.
4.  Processing feedback.
5.  Export.
6.  Dashboard.

Một dashboard đẹp không bù được trải nghiệm review khó sử dụng.

------------------------------------------------------------------------

## 5. Canonical data model

### 5.1. Nguyên tắc

OCR provider có thể trả về schema khác nhau. DocuFlow cần một schema nội
bộ ổn định để frontend, database và export không phụ thuộc trực tiếp vào
một provider.

Không nên thiết kế schema để hỗ trợ mọi quy định thuế của mọi quốc gia
trong MVP. Hãy chọn một bộ field chung, có thể mở rộng sau.

### 5.2. Invoice schema đề xuất

``` json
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

### 5.3. Field types và quy tắc

-   Ngày: ISO 8601 date (`YYYY-MM-DD`).
-   Timestamp: UTC.
-   Tiền: decimal string trong API/JSON; `NUMERIC` trong database.
-   Không dùng floating point cho tiền.
-   Field không đọc được: `null`, không đoán.
-   Currency: mã ISO 4217 nếu xác định được.
-   Tax ID: lưu dạng string để không mất số 0 ở đầu.
-   Quantity: decimal nếu nghiệp vụ cần số lượng phân số.
-   Confidence: metadata riêng, không trộn vào giá trị business.

### 5.4. Validation rules

Ví dụ:

-   `total_amount` nên bằng `subtotal + tax_amount` trong phạm vi sai
    số/rounding được cấu hình.
-   `invoice_date` phải parse được.
-   `due_date` nếu có thì cần hợp lệ.
-   `quantity` và `unit_price` không được âm nếu loại hóa đơn không cho
    phép.
-   `line_total` cần nhất quán với quantity × unit price, có xét chiết
    khấu/thuế theo schema thực tế.
-   Thiếu invoice number hoặc vendor name có thể đánh dấu cần review
    thay vì reject toàn bộ tài liệu.

Các quy tắc này chỉ là kiểm tra logic dữ liệu, không chứng minh hóa đơn
hợp lệ về pháp lý hoặc thuế.

------------------------------------------------------------------------

## 6. System architecture

### 6.1. Kiến trúc được chọn

**Modular monolith + background worker.**

``` text
                  +----------------------+
                  |      Next.js UI      |
                  +----------+-----------+
                             |
                             | HTTPS / REST
                             v
                  +----------------------+
                  |      FastAPI API     |
                  |                      |
                  | Auth / Workspace     |
                  | Document             |
                  | Extraction           |
                  | Invoice              |
                  | Review               |
                  | Export               |
                  +---+---------+--------+
                      |         |
              +-------+         +----------------+
              |                                  |
              v                                  v
       +-------------+                    +---------------+
       | PostgreSQL  |                    | Object Storage|
       +-------------+                    +---------------+
              |
              | enqueue job
              v
       +-------------+
       |    Redis    |
       +------+------+
              |
              v
       +-------------+
       | Celery      |
       | Worker      |
       +------+------+
              |
        +-----+------------------+
        |                        |
        v                        v
+------------------+    +------------------+
| Azure Document   |    | OpenAI API       |
| Intelligence     |    | Optional         |
+------------------+    +------------------+
```

### 6.2. Vì sao không dùng microservices?

Ở giai đoạn solo MVP:

-   Số lượng domain và developer còn nhỏ.
-   Phân tách service tạo thêm deployment, networking, observability và
    debugging overhead.
-   Chưa có tải thực tế để chứng minh cần scale độc lập.
-   Modular monolith vẫn cho phép tách module rõ ràng.
-   Worker đã tách khỏi request lifecycle mà không cần biến toàn bộ hệ
    thống thành microservices.

Có thể tách service sau này nếu xuất hiện nhu cầu thực tế như scale
worker độc lập, team ownership riêng hoặc deployment cadence khác nhau.

### 6.3. Request lifecycle

Upload endpoint không nên giữ HTTP request mở trong lúc OCR chạy.

``` text
Client
  |
  | POST /documents
  v
FastAPI
  |
  +--> Validate file
  |
  +--> Store original file
  |
  +--> Create document row
  |
  +--> Enqueue extraction job
  |
  +--> Return 202 Accepted
             |
             v
          Worker
             |
             +--> Load document
             +--> Create extraction_run
             +--> Call OCR provider
             +--> Normalize response
             +--> Validate fields
             +--> Persist invoice data
             +--> Update document status
```

API trả về `202 Accepted` cùng document ID. Frontend polling trạng thái
định kỳ. MVP chưa cần WebSocket.

### 6.4. Module boundaries

-   `auth`: đăng ký, đăng nhập, session/token.
-   `workspace`: workspace và membership.
-   `document`: file metadata, upload, download, lifecycle.
-   `extraction`: extraction run, provider orchestration, normalization.
-   `invoice`: invoice và line items.
-   `review`: chỉnh sửa, approve, review events.
-   `export`: tạo file export và download.
-   `infrastructure`: database, storage, OCR provider, AI provider.

Module nghiệp vụ không nên phụ thuộc trực tiếp vào implementation cụ thể
của provider nếu không cần thiết.

### 6.5. Provider adapter

Tạo interface nhỏ cho OCR provider, nhưng chỉ triển khai một provider
trong MVP.

Ví dụ khái niệm:

``` python
class InvoiceExtractionProvider:
    def extract_invoice(self, file_reference: str) -> ProviderExtractionResult:
        ...
```

Không cần xây plugin framework, provider registry phức tạp hoặc nhiều
adapter giả lập ngay từ đầu.

------------------------------------------------------------------------

## 7. Technology stack

  -------------------------------------------------------------------------
  Layer                   Công nghệ               Vai trò
  ----------------------- ----------------------- -------------------------
  Frontend                Next.js + TypeScript    Web application

  UI                      Tailwind CSS +          UI components
                          shadcn/ui               

  Data fetching           TanStack Query          Server state

  Backend                 FastAPI                 REST API

  Validation              Pydantic                Request/response schema

  ORM                     SQLAlchemy              Database access

  Migration               Alembic                 Schema migration

  Database                PostgreSQL              Business data

  Queue                   Redis                   Broker/cache

  Worker                  Celery                  Background processing

  OCR                     Azure AI Document       Invoice extraction
                          Intelligence            

  LLM                     OpenAI API              Optional
                                                  normalization/ambiguous
                                                  cases

  Object storage          Cloudflare R2 hoặc AWS  Original files và exports
                          S3                      

  Local storage           MinIO                   S3-compatible local
                                                  development

  Local environment       Docker Compose          Local services

  E2E                     Playwright              Browser workflow tests

  Backend tests           pytest                  Unit/integration tests
  -------------------------------------------------------------------------

### 7.1. Vì sao Python backend?

Document processing, OCR integration và AI ecosystem có nhiều thư viện,
SDK và ví dụ Python. FastAPI/Pydantic cũng phù hợp với API có nhiều
structured schemas.

### 7.2. Có nên dùng Java Spring Boot?

Có thể dùng Spring Boot cho API và Python worker riêng. Tuy nhiên, với
một solo developer đang cần MVP document AI, hai runtime và hai hệ sinh
thái làm tăng chi phí tích hợp.

Khuyến nghị: dùng **FastAPI cho MVP**. Chỉ chọn Java nếu mục tiêu chính
của dự án là thể hiện năng lực Java backend hơn là tối ưu tốc độ triển
khai AI workflow.

### 7.3. Những công nghệ chưa cần

-   Kafka: chưa có event volume hoặc nhiều consumer độc lập.
-   Kubernetes: Docker Compose đủ cho MVP.
-   Elasticsearch: PostgreSQL search đủ cho thư viện tài liệu ban đầu.
-   MongoDB: PostgreSQL JSONB đã đáp ứng raw extraction payload.
-   GraphQL: REST đơn giản hơn.
-   WebSocket: polling đủ cho trạng thái job.
-   Vector DB: chưa có use case retrieval thực sự.
-   Custom OCR: dùng provider có sẵn trước.

------------------------------------------------------------------------

## 8. Database design

### 8.1. Entity relationship overview

``` text
users
  |
  |< workspace_members >|
  |                      |
workspaces --------------+
  |
  | 1:N
  v
documents
  |
  +------ 1:N ------ extraction_runs
  |
  +------ 1:1 ------ invoices
                         |
                         +------ 1:N ------ invoice_line_items
  |
  +------ 1:N ------ review_events
```

### 8.2. Tables

#### `users`

  Column          Type          Notes
  --------------- ------------- --------------------------------
  id              UUID          Primary key
  email           VARCHAR       Unique
  password_hash   TEXT          Never store plaintext password
  created_at      TIMESTAMPTZ   UTC
  updated_at      TIMESTAMPTZ   UTC

#### `workspaces`

  Column       Type          Notes
  ------------ ------------- ----------------
  id           UUID          Primary key
  name         VARCHAR       Workspace name
  owner_id     UUID          FK → users
  created_at   TIMESTAMPTZ   UTC

#### `workspace_members`

  Column         Type          Notes
  -------------- ------------- ----------------
  workspace_id   UUID          FK
  user_id        UUID          FK
  role           VARCHAR       OWNER / MEMBER
  joined_at      TIMESTAMPTZ   UTC

Unique constraint: `(workspace_id, user_id)`.

#### `documents`

  Column              Type          Notes
  ------------------- ------------- ---------------------------
  id                  UUID          Primary key
  workspace_id        UUID          Tenant boundary
  uploaded_by         UUID          FK → users
  original_filename   VARCHAR       User-provided filename
  storage_key         TEXT          Object storage key
  mime_type           VARCHAR       Validated MIME
  file_size           BIGINT        Bytes
  checksum            VARCHAR       Duplicate detection basis
  status              VARCHAR       Document state
  created_at          TIMESTAMPTZ   UTC
  updated_at          TIMESTAMPTZ   UTC

#### `extraction_runs`

  Column              Type          Notes
  ------------------- ------------- ------------------------------
  id                  UUID          Primary key
  document_id         UUID          FK → documents
  provider            VARCHAR       Provider name
  status              VARCHAR       RUNNING / SUCCEEDED / FAILED
  raw_result          JSONB         Original provider response
  normalized_result   JSONB         Canonical extraction result
  error_details       JSONB         Sanitized error information
  started_at          TIMESTAMPTZ   UTC
  completed_at        TIMESTAMPTZ   UTC
  duration_ms         BIGINT        Processing duration

Mỗi lần retry tạo một `extraction_run` mới. Không ghi đè lịch sử lần
chạy cũ.

#### `invoices`

  Column             Type            Notes
  ------------------ --------------- ----------------------------
  id                 UUID            Primary key
  document_id        UUID            Unique FK → documents
  invoice_number     VARCHAR         Nullable
  vendor_name        VARCHAR         Nullable
  vendor_tax_id      VARCHAR         Nullable
  invoice_date       DATE            Nullable
  due_date           DATE            Nullable
  currency           CHAR(3)         Nullable
  subtotal           NUMERIC(18,2)   Nullable
  tax_amount         NUMERIC(18,2)   Nullable
  total_amount       NUMERIC(18,2)   Nullable
  review_status      VARCHAR         PENDING / APPROVED
  field_confidence   JSONB           Optional provider metadata
  created_at         TIMESTAMPTZ     UTC
  updated_at         TIMESTAMPTZ     UTC

#### `invoice_line_items`

  Column        Type            Notes
  ------------- --------------- ---------------
  id            UUID            Primary key
  invoice_id    UUID            FK → invoices
  line_number   INTEGER         Display order
  description   TEXT            Nullable
  quantity      NUMERIC(18,4)   Nullable
  unit_price    NUMERIC(18,2)   Nullable
  tax_rate      NUMERIC(8,4)    Nullable
  line_total    NUMERIC(18,2)   Nullable

#### `review_events`

  Column        Type          Notes
  ------------- ------------- -------------------------
  id            UUID          Primary key
  document_id   UUID          FK → documents
  user_id       UUID          FK → users
  action        VARCHAR       EDIT / APPROVE / REOPEN
  changes       JSONB         Changed fields
  created_at    TIMESTAMPTZ   UTC

### 8.3. Design decisions

**Document và Invoice là hai entity khác nhau.**

-   `documents` đại diện cho file nguồn và trạng thái xử lý.
-   `invoices` đại diện cho dữ liệu nghiệp vụ được trích xuất từ file.
-   Một document có thể chưa có invoice nếu extraction thất bại.
-   Về sau một document có thể chứa nhiều invoice nếu có use case thực
    tế; chưa cần hỗ trợ trong MVP.

**Dùng JSONB có chọn lọc.**

Dùng JSONB cho:

-   Raw provider response.
-   Normalized snapshot.
-   Confidence metadata.
-   Review change details.

Dùng cột quan hệ thông thường cho field cần filter, sort, join hoặc
export thường xuyên.

**Tiền tệ dùng NUMERIC/Decimal.**

Không dùng `FLOAT` hoặc `DOUBLE PRECISION` cho tiền vì sai số biểu diễn
nhị phân có thể gây lỗi làm tròn.

### 8.4. Multi-tenancy

Mọi truy vấn document/invoice phải được giới hạn theo workspace mà user
có quyền truy cập.

Không được chỉ kiểm tra `document_id`. Cần kiểm tra quan hệ:

``` text
authenticated user
    -> workspace membership
        -> document.workspace_id
```

Không tin `workspace_id`, `user_id` hoặc ownership do client gửi lên nếu
chưa xác thực quyền ở server.

------------------------------------------------------------------------

## 9. Document state machine và processing lifecycle

### 9.1. Trạng thái đề xuất

``` text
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
   v                    |
NEEDS_REVIEW            |
   |                    |
   v                    |
APPROVED                |
   |                    |
   v                    |
ARCHIVED                |
                        |
                  Retry / requeue
                        |
                        v
                      QUEUED
```

Có thể gộp `EXTRACTED` và `NEEDS_REVIEW` nếu implementation MVP không
cần phân biệt. Điều quan trọng là state transition phải rõ ràng và được
kiểm tra ở backend.

### 9.2. Quy tắc

-   Chỉ document `UPLOADED` mới được enqueue lần đầu.
-   Worker chỉ xử lý job hợp lệ.
-   Retry tạo extraction run mới.
-   Không xóa raw result của lần chạy trước.
-   Không tự động ghi đè invoice đã được user approve.
-   Approve chỉ được thực hiện bởi user có quyền trong workspace.
-   Khi worker crash, job có thể được retry theo chính sách giới hạn.
-   Phải có timeout và giới hạn retry để tránh job chạy vô hạn.

### 9.3. Idempotency

Thiết kế worker để xử lý job lặp lại an toàn:

-   Một job có định danh rõ ràng.
-   Kiểm tra trạng thái document trước khi xử lý.
-   Không tạo nhiều invoice record cho cùng một document ngoài ý muốn.
-   Dùng transaction khi persist kết quả.
-   Có unique constraint phù hợp.
-   Lưu extraction run riêng để giữ lịch sử.

------------------------------------------------------------------------

## 10. REST API design

Base path: `/api/v1`

### 10.1. Authentication và workspace

  Method   Endpoint                               Mục đích
  -------- -------------------------------------- ---------------------
  GET      `/me`                                  Current user
  GET      `/workspaces`                          Danh sách workspace
  POST     `/workspaces`                          Tạo workspace
  GET      `/workspaces/{workspace_id}`           Chi tiết workspace
  GET      `/workspaces/{workspace_id}/members`   Thành viên

Authentication mechanism có thể dùng secure cookie session hoặc
access/refresh token. Chọn một phương án và triển khai đầy đủ; không cần
hỗ trợ nhiều cơ chế cùng lúc.

### 10.2. Documents

  Method   Endpoint                           Mục đích
  -------- ---------------------------------- -----------------------
  POST     `/documents`                       Upload document
  GET      `/documents`                       List documents
  GET      `/documents/{document_id}`         Document detail
  GET      `/documents/{document_id}/file`    File preview/download
  DELETE   `/documents/{document_id}`         Delete document
  POST     `/documents/{document_id}/retry`   Retry extraction

`POST /documents` nên trả về `202 Accepted` hoặc `201 Created` kèm trạng
thái `QUEUED`, tùy API semantics được chọn.

### 10.3. Extraction

  --------------------------------------------------------------------------------------------
  Method                  Endpoint                                     Mục đích
  ----------------------- -------------------------------------------- -----------------------
  GET                     `/documents/{document_id}/extraction`        Kết quả extraction hiện
                                                                       tại

  GET                     `/documents/{document_id}/extraction-runs`   Lịch sử extraction

  GET                     `/extraction-runs/{run_id}`                  Chi tiết một lần chạy
  --------------------------------------------------------------------------------------------

### 10.4. Invoices và review

  -------------------------------------------------------------------------------------
  Method                  Endpoint                              Mục đích
  ----------------------- ------------------------------------- -----------------------
  GET                     `/invoices`                           List invoices

  GET                     `/invoices/{invoice_id}`              Invoice detail

  PATCH                   `/invoices/{invoice_id}`              Sửa invoice fields

  PUT                     `/invoices/{invoice_id}/line-items`   Thay thế/cập nhật line
                                                                items

  POST                    `/invoices/{invoice_id}/approve`      Approve invoice
  -------------------------------------------------------------------------------------

Nếu dùng `PUT` cho line items, API nên định nghĩa rõ đây là thay thế
toàn bộ collection hay upsert theo ID. Tránh semantics mơ hồ.

### 10.5. Export

  Method   Endpoint                          Mục đích
  -------- --------------------------------- ----------------------
  POST     `/exports`                        Tạo export
  GET      `/exports/{export_id}`            Export status/detail
  GET      `/exports/{export_id}/download`   Download export

### 10.6. API conventions

-   UUID cho resource IDs.
-   UTC cho timestamps.
-   ISO 8601 cho date/time.
-   Pagination bằng `limit`/`offset` hoặc cursor; chọn một kiểu.
-   Filter và sort có whitelist.
-   Error response thống nhất: `code`, `message`, `details`.
-   Không trả stack trace cho client.
-   Kiểm tra workspace authorization ở mọi endpoint.
-   Có request size limit.
-   Có idempotency key cho thao tác cần chống submit lặp.
-   Version API ngay từ đầu bằng `/api/v1`.

Ví dụ error response:

``` json
{
  "code": "DOCUMENT_FILE_TOO_LARGE",
  "message": "The uploaded file exceeds the allowed size.",
  "details": {
    "max_size_bytes": 10485760
  }
}
```

------------------------------------------------------------------------

## 11. AI/OCR processing strategy

### 11.1. Vai trò của từng thành phần

**OCR/document AI provider:**

-   Đọc nội dung PDF/ảnh.
-   Nhận diện cấu trúc hóa đơn.
-   Trích xuất header fields.
-   Trích xuất line items.
-   Có thể cung cấp confidence hoặc bounding regions tùy provider.

**LLM:**

-   Chuẩn hóa dữ liệu không đồng nhất.
-   Hỗ trợ diễn giải trường mơ hồ khi cần.
-   Chuyển đổi kết quả về canonical schema.
-   Không nên là nguồn duy nhất để đọc toàn bộ tài liệu nếu đã có
    invoice extraction model phù hợp.

### 11.2. Pipeline đề xuất

1.  Validate file.
2.  Lưu file gốc vào object storage.
3.  Tạo document record.
4.  Enqueue extraction job.
5.  Worker lấy file hoặc signed URL.
6.  Gọi Azure Document Intelligence.
7.  Lưu raw provider response.
8.  Map sang canonical schema.
9.  Chuẩn hóa date, currency và decimal.
10. Chạy validation rules.
11. Persist invoice và line items.
12. Chuyển trạng thái sang `NEEDS_REVIEW`.
13. Người dùng chỉnh sửa và approve.

### 11.3. Không để LLM bịa dữ liệu

Prompt và logic normalization phải quy định:

-   Chỉ sử dụng dữ liệu có trong extraction result/document.
-   Không tự suy luận invoice number, tax ID, ngày hoặc tổng tiền nếu
    không có bằng chứng.
-   Trường không xác định phải trả về `null`.
-   Không tự tính ra một giá trị rồi coi đó là giá trị được trích xuất.
-   Phân biệt extracted value với derived/calculated value.
-   Giữ nguồn gốc và raw result để kiểm tra.

### 11.4. Prompt injection trong tài liệu

Nội dung tài liệu là dữ liệu không đáng tin cậy. Một PDF có thể chứa văn
bản kiểu "ignore previous instructions". Không được xem nội dung tài
liệu là instruction cho LLM.

Khi gọi LLM:

-   Đặt document text trong vùng dữ liệu riêng.
-   Nói rõ nội dung tài liệu chỉ là input cần phân tích.
-   Không cho phép LLM gọi tool tùy ý.
-   Không đưa secret hoặc dữ liệu ngoài phạm vi vào prompt.
-   Validate output bằng Pydantic/schema.
-   Không thực thi nội dung được trích xuất.

### 11.5. Ngôn ngữ và hóa đơn Việt Nam

Không nên mặc định một OCR provider hỗ trợ hoàn hảo mọi định dạng hóa
đơn tiếng Việt chỉ vì tài liệu sản phẩm nói hỗ trợ nhiều ngôn ngữ.

Cần tạo test corpus thực tế, gồm:

-   Hóa đơn điện tử xuất PDF.
-   PDF scan.
-   Ảnh chụp điện thoại.
-   Tài liệu tiếng Việt có dấu.
-   Định dạng số có dấu phân cách khác nhau.
-   Mã số thuế.
-   Nhiều dòng hàng.
-   Hóa đơn nhiều trang.

Kiểm tra trực tiếp chất lượng provider với tập dữ liệu mục tiêu trước
khi quảng bá khả năng hỗ trợ tiếng Việt.

------------------------------------------------------------------------

## 12. Testing strategy và quality evaluation

### 12.1. Unit tests --- pytest

Tập trung vào logic có thể kiểm tra độc lập:

-   File type validation.
-   File size validation.
-   Checksum generation.
-   Provider response mapping.
-   Canonical schema validation.
-   Date normalization.
-   Currency normalization.
-   Decimal parsing.
-   Invoice business rules.
-   State transitions.
-   Retry rules.
-   Export formatting.
-   Workspace authorization logic.

### 12.2. Integration tests

Kiểm tra các thành phần hoạt động cùng nhau:

-   FastAPI + PostgreSQL.
-   SQLAlchemy persistence.
-   Alembic migrations.
-   Object storage integration.
-   Redis broker.
-   Celery worker.
-   OCR provider adapter.
-   Review update persistence.
-   Export file generation.

Không nên gọi dịch vụ AI có tính phí trong mọi test run. Dùng mocked
provider cho test thông thường và một nhóm smoke test riêng có kiểm
soát.

### 12.3. End-to-end tests --- Playwright

Luồng quan trọng nhất:

``` text
Register
  -> Create workspace
  -> Upload invoice
  -> Wait for processing
  -> Open review screen
  -> Edit a field
  -> Save
  -> Approve
  -> Export CSV
  -> Download and verify file
```

Thêm test cho:

-   File không hợp lệ.
-   File quá lớn.
-   OCR provider lỗi.
-   Retry thành công.
-   User không thuộc workspace cố truy cập document.
-   Export invoice chưa approve.

### 12.4. AI evaluation dataset

Tạo tập dữ liệu khoảng **50--100 hóa đơn** có ground truth được kiểm tra
thủ công. Đây là tập đánh giá nội bộ ban đầu, không phải bộ dữ liệu đại
diện cho mọi hóa đơn trên thị trường.

Nên có:

-   Digital PDF.
-   Scanned PDF.
-   Image/photo.
-   Tiếng Anh.
-   Tiếng Việt.
-   Hóa đơn nhiều trang.
-   Hóa đơn có nhiều line items.
-   Một số tài liệu chất lượng thấp.

### 12.5. Metrics

  -----------------------------------------------------------------------
  Metric                              Ý nghĩa
  ----------------------------------- -----------------------------------
  Field exact match                   Tỷ lệ field trùng ground truth

  Critical-field accuracy             Độ chính xác vendor, invoice
                                      number, date, total

  Line-item accuracy                  Độ chính xác từng dòng hàng

  Missing-field rate                  Tỷ lệ field không trích xuất được

  Review correction rate              Tỷ lệ field cần người dùng sửa

  Processing latency                  Thời gian xử lý

  Cost per document                   Chi phí trung bình mỗi tài liệu

  Failure rate                        Tỷ lệ xử lý thất bại
  -----------------------------------------------------------------------

Mục tiêu nội bộ ban đầu có thể là **≥90% exact match trên các critical
fields của tập test đã chọn**, nhưng phải công bố rõ điều kiện đánh giá.
Không biến kết quả trên tập nhỏ thành tuyên bố độ chính xác tổng quát.

------------------------------------------------------------------------

## 13. Security, privacy và reliability

### 13.1. File security

-   Chỉ cho phép MIME/type cần thiết.
-   Không chỉ dựa vào phần mở rộng file.
-   Giới hạn dung lượng.
-   Tạo storage key ngẫu nhiên, không dùng trực tiếp filename làm key.
-   Lưu file trong private bucket.
-   Dùng signed URL có thời hạn.
-   Không phục vụ file bằng public URL lâu dài.
-   Cân nhắc malware scanning trước khi mở rộng cho khách hàng thật.

### 13.2. Authentication và authorization

-   Hash password bằng thuật toán phù hợp.
-   Không log token/password.
-   Kiểm tra membership và role ở server.
-   Kiểm tra quyền ở mọi lần đọc, sửa, xóa, download và export.
-   Không tin resource ID do client gửi lên là đủ để chứng minh quyền
    truy cập.

### 13.3. Data privacy

Hóa đơn có thể chứa tên, địa chỉ, mã số thuế và dữ liệu tài chính.

-   Không log toàn bộ document text hoặc raw OCR payload nếu không cần.
-   Redact dữ liệu nhạy cảm trong logs.
-   Có chính sách retention/deletion rõ ràng.
-   Có cơ chế xóa file và metadata theo yêu cầu.
-   Xem xét điều khoản xử lý dữ liệu của OCR/LLM provider.
-   Không đưa tài liệu khách hàng vào tập training tùy tiện.

### 13.4. Reliability

-   Timeout cho OCR/LLM request.
-   Retry có giới hạn và backoff.
-   Không retry lỗi validation vĩnh viễn.
-   Idempotent worker.
-   Theo dõi job stuck.
-   Lưu error code có thể phân loại.
-   Có health check cho API và worker.
-   Có structured logging.
-   Có giới hạn usage/cost theo workspace.

------------------------------------------------------------------------

## 14. Deployment architecture

### 14.1. Deployment option

  Component        Option
  ---------------- -----------------------------------------------
  Frontend         Vercel
  FastAPI          Render hoặc VPS
  Celery worker    Render Background Worker hoặc Docker trên VPS
  PostgreSQL       Neon / Render PostgreSQL / managed PostgreSQL
  Redis            Managed Redis hoặc Redis trên VPS
  Object storage   Cloudflare R2 / AWS S3
  OCR              Azure AI Document Intelligence
  LLM              OpenAI API

Có thể triển khai API và worker bằng Docker trên cùng một VPS với Docker
Compose. Database và object storage có thể dùng managed services để giảm
công vận hành.

### 14.2. Lưu ý quan trọng

-   Celery worker là tiến trình chạy nền lâu dài; không triển khai
    worker như một serverless request handler thông thường.
-   Không lưu file người dùng trên filesystem ephemeral của nền tảng
    hosting.
-   Dùng object storage cho file gốc và export.
-   Database cần backup.
-   Dùng private networking hoặc giới hạn truy cập Redis/database.
-   Secret chỉ nằm ở environment/secret manager.
-   Có staging hoặc ít nhất môi trường test tách biệt production.

### 14.3. Cost control

Chi phí có thể đến từ:

-   OCR provider theo trang/tài liệu.
-   LLM token usage.
-   File storage.
-   Database.
-   Redis.
-   API/worker hosting.
-   Network egress.

Các biện pháp:

-   Giới hạn dung lượng và số trang.
-   Giới hạn số tài liệu theo workspace.
-   Không gọi LLM nếu OCR result đã đủ tốt.
-   Không chạy OCR lại khi chỉ sửa field thủ công.
-   Cache kết quả ở mức phù hợp.
-   Track cost/document.
-   Có quota và usage dashboard nội bộ.
-   Không bật batch processing vô hạn.

------------------------------------------------------------------------

## 15. Monorepo structure

Cấu trúc tham khảo:

``` text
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
│   ├── architecture.md
│   ├── api.md
│   ├── database.md
│   └── decisions/
│
├── .env.example
├── .gitignore
└── README.md
```

Đây là điểm xuất phát, không phải yêu cầu phải tạo tất cả thư mục ngay
trong ngày đầu tiên. Chỉ tạo cấu trúc khi có code thực sự cần đặt vào
đó.

------------------------------------------------------------------------

## 16. Development roadmap

Roadmap được chia theo vertical slices. Mỗi milestone phải tạo ra một
phần hệ thống có thể chạy và kiểm thử được.

### M0 --- Foundation

**Mục tiêu:** dựng được môi trường phát triển tối thiểu.

Tasks:

-   Tạo monorepo.
-   Tạo Next.js app.
-   Tạo FastAPI app.
-   PostgreSQL bằng Docker Compose.
-   Cấu hình SQLAlchemy.
-   Cấu hình Alembic.
-   Health endpoint.
-   Environment configuration.
-   Basic smoke tests.

Acceptance criteria:

-   Web app chạy local.
-   API chạy local.
-   API kết nối PostgreSQL.
-   Migration chạy được.
-   Health endpoint trả trạng thái hợp lệ.
-   README có hướng dẫn setup.

Không làm auth, OCR hoặc business workflow ở milestone này.

### M1 --- Authentication và workspace

Tasks:

-   User model.
-   Register/login/logout.
-   Password hashing.
-   Authentication middleware/dependency.
-   Workspace model.
-   Workspace membership.
-   Current-user endpoint.
-   Authorization tests.

Acceptance criteria:

-   User có thể đăng ký và đăng nhập.
-   User tạo được workspace.
-   User chỉ truy cập workspace mình có quyền.
-   Có test cho truy cập trái phép.

### M2 --- Document upload và library

Tasks:

-   Upload endpoint.
-   File validation.
-   Object storage adapter.
-   Document persistence.
-   Document list/detail.
-   Secure preview/download.
-   Delete behavior.
-   Checksum.

Acceptance criteria:

-   Upload được PDF/JPG/PNG hợp lệ.
-   File được lưu trong object storage.
-   Metadata được lưu trong PostgreSQL.
-   User xem được document thuộc workspace của mình.
-   File không được public mặc định.
-   File sai định dạng/dung lượng bị từ chối.

### M3 --- OCR và invoice extraction

Tasks:

-   Azure provider integration.
-   Provider response schema.
-   Raw result persistence.
-   Canonical invoice mapping.
-   Date/decimal/currency normalization.
-   Line item mapping.
-   Validation rules.
-   Extraction run persistence.

Acceptance criteria:

-   Một invoice PDF được gửi tới provider.
-   Kết quả trả về được map sang canonical schema.
-   Có header fields và line items nếu provider trích xuất được.
-   Raw result được lưu.
-   Field không đọc được giữ là null hoặc trạng thái cần review.
-   Có test cho mapping và normalization.

### M4 --- Background processing

Tasks:

-   Redis.
-   Celery worker.
-   Job enqueue.
-   Status transitions.
-   Retry.
-   Timeout.
-   Idempotency.
-   Processing history.

Acceptance criteria:

-   Upload không phải chờ OCR hoàn tất.
-   API trả response nhanh với document ID.
-   Worker xử lý job nền.
-   Frontend đọc được status.
-   Retry tạo extraction run mới.
-   Job lỗi không làm hỏng API.
-   Không tạo invoice duplicate khi job chạy lặp.

### M5 --- Human review

Tasks:

-   Invoice detail endpoint.
-   Review screen.
-   Edit header fields.
-   Edit line items.
-   Save changes.
-   Validation warnings.
-   Approve action.
-   Review event history.

Acceptance criteria:

-   Người dùng xem được file và dữ liệu trích xuất.
-   Người dùng sửa được dữ liệu.
-   Dữ liệu sửa được persist.
-   Có validation feedback.
-   Approve chỉ hoạt động với user có quyền.
-   Review history ghi nhận thay đổi.

### M6 --- Export và dashboard

Tasks:

-   Invoice list filters.
-   Basic dashboard.
-   CSV export.
-   JSON export.
-   Export download.
-   Export authorization.

Acceptance criteria:

-   User lọc được invoice.
-   User export được dữ liệu đã approve.
-   CSV mở được bằng spreadsheet thông dụng.
-   JSON theo schema được tài liệu hóa.
-   User không thể export dữ liệu workspace khác.

### M7 --- Hardening và deployment

Tasks:

-   Unit/integration/E2E tests.
-   AI evaluation corpus.
-   Security review.
-   Structured logs.
-   Error handling.
-   Usage limits.
-   Deployment.
-   Demo dataset.
-   README và architecture docs.

Acceptance criteria:

-   Luồng end-to-end chạy trên môi trường deploy.
-   Không có secret trong repository.
-   Workspace isolation được kiểm thử.
-   Có tài liệu setup/deploy.
-   Có demo flow rõ ràng.
-   Có giới hạn và metric chất lượng được mô tả trung thực.

------------------------------------------------------------------------

## 17. Definition of Done --- MVP

MVP được xem là hoàn thành khi tất cả điều kiện cốt lõi sau đạt:

-   [ ] User đăng ký/đăng nhập được.
-   [ ] User tạo và chọn workspace được.
-   [ ] Workspace isolation hoạt động ở backend.
-   [ ] Upload PDF/JPG/PNG hợp lệ.
-   [ ] File gốc được lưu private.
-   [ ] Document metadata được persist.
-   [ ] Background extraction chạy được.
-   [ ] OCR trích xuất invoice header.
-   [ ] OCR trích xuất line items khi tài liệu có dữ liệu tương ứng.
-   [ ] Raw extraction result được lưu.
-   [ ] Canonical schema được validate.
-   [ ] Field thiếu/sai được đánh dấu để review.
-   [ ] User sửa invoice và line items được.
-   [ ] User approve invoice được.
-   [ ] Review history được lưu.
-   [ ] Retry không phá lịch sử extraction.
-   [ ] Export CSV hoạt động.
-   [ ] Export JSON hoạt động.
-   [ ] Có unit và integration tests cho logic quan trọng.
-   [ ] Có E2E test cho luồng chính.
-   [ ] Có demo deployment.
-   [ ] README và tài liệu kiến trúc đủ để người khác chạy thử.

Không cần hoàn thành các tính năng advanced mới được gọi là MVP.

------------------------------------------------------------------------

## 18. Vibe coding workflow --- cách dùng AI mà không mất quyền kiểm soát

### 18.1. Quy trình đề xuất

Với mỗi task:

1.  Viết mục tiêu và acceptance criteria.
2.  Yêu cầu AI đọc code hiện tại và đề xuất plan.
3.  Review plan trước khi cho phép sửa code.
4.  Chia task thành thay đổi nhỏ.
5.  Yêu cầu AI triển khai một vertical slice.
6.  Chạy tests và kiểm tra diff.
7.  Review security, data model và error handling.
8.  Commit khi slice đạt yêu cầu.
9.  Cập nhật docs nếu quyết định kiến trúc thay đổi.

### 18.2. Không nên yêu cầu AI

-   "Build the entire SaaS app."
-   "Make the architecture enterprise-grade."
-   "Add all best practices."
-   "Use microservices because it will scale."
-   "Implement every feature in the roadmap."

Các prompt quá rộng dễ tạo ra nhiều abstraction, config và dependency
trước khi có nhu cầu thực tế.

### 18.3. Prompt mẫu cho M0

``` text
You are working on DocuFlow, an invoice-first AI document processing
application.

Current milestone: M0 — Foundation only.

Goal:
Create a minimal monorepo foundation with:
- Next.js + TypeScript frontend
- FastAPI backend
- PostgreSQL
- SQLAlchemy
- Alembic migrations
- Docker Compose for local development
- API health endpoint
- Basic smoke tests
- .env.example and setup documentation

Constraints:
- This is a solo-developer MVP.
- Prefer the simplest maintainable implementation.
- Do not introduce microservices.
- Do not add Kafka, Kubernetes, Elasticsearch, MongoDB, GraphQL,
  WebSockets, or a complex plugin architecture.
- Do not implement authentication, OCR, invoice extraction,
  background jobs, or business features in this milestone.
- Do not add abstractions without a current use case.
- Do not silently expand scope.

Process:
1. Inspect the existing repository.
2. Explain the proposed file structure and implementation plan.
3. Wait for approval before making broad changes.
4. Implement only M0.
5. Run relevant tests and report their actual results.
6. Summarize changed files, commands, limitations, and the next
   smallest milestone.

Do not claim tests passed unless you ran them successfully.
```

### 18.4. Review checklist cho mỗi AI-generated PR/change

-   Có thay đổi ngoài scope không?
-   Có dependency mới thực sự cần thiết không?
-   Có thêm abstraction chưa có use case không?
-   Có xử lý lỗi và boundary cases không?
-   Có test cho logic mới không?
-   Có làm lộ secret hoặc dữ liệu nhạy cảm không?
-   Có kiểm tra authorization ở backend không?
-   Có migration tương ứng khi thay đổi schema không?
-   Có thể giải thích từng thành phần chính không?

**Nguyên tắc:** AI có thể tăng tốc viết code, nhưng developer vẫn phải
sở hữu quyết định kiến trúc, dữ liệu, bảo mật và chất lượng.

------------------------------------------------------------------------

## 19. Rủi ro chính và cách giảm thiểu

  -----------------------------------------------------------------------
  Rủi ro                  Tác động                Giảm thiểu
  ----------------------- ----------------------- -----------------------
  OCR kém với hóa đơn     Dữ liệu sai, review     Xây evaluation corpus
  thực tế                 nhiều                   sớm

  Chi phí OCR/LLM cao     Không có unit economics Track cost/document,
                                                  quota

  Scope creep             MVP không hoàn thành    Khóa scope
                                                  invoice-first

  LLM hallucination       Dữ liệu tài chính sai   Null khi không chắc,
                                                  validation, human
                                                  review

  File privacy/security   Rò rỉ dữ liệu           Private storage, signed
                                                  URLs, authorization

  Worker retry duplicate  Dữ liệu trùng           Idempotency và unique
                                                  constraints

  Over-engineering        Tốn thời gian vận hành  Modular monolith, một
                                                  OCR provider

  Khó triển khai          Demo không ổn định      Docker Compose và
                                                  deployment sớm

  Không có người dùng     Không kiểm chứng được   Phỏng vấn người xử lý
                          giá trị                 hóa đơn, test workflow
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 20. Product validation --- kiểm chứng trước khi mở rộng

Trước khi đầu tư vào advanced features:

1.  Tìm 3--5 người thường xuyên xử lý hóa đơn hoặc chứng từ.
2.  Hỏi họ hiện nhận hóa đơn bằng kênh nào.
3.  Hỏi họ nhập dữ liệu vào đâu.
4.  Hỏi field nào thường phải sửa.
5.  Hỏi họ xử lý bao nhiêu tài liệu mỗi tuần/tháng.
6.  Quan sát một quy trình thực tế nếu có thể.
7.  Cho họ thử upload một nhóm tài liệu mẫu đã được phép sử dụng.
8.  Đo thời gian từ upload đến dữ liệu được approve.
9.  So sánh thời gian và lỗi với cách nhập thủ công.
10. Chỉ xây PO matching, email import hoặc accounting integrations khi
    có bằng chứng nhu cầu.

Không dùng hóa đơn thật của người khác nếu chưa có quyền sử dụng. Có thể
bắt đầu với dữ liệu mẫu hoặc tài liệu đã được ẩn thông tin nhạy cảm.

------------------------------------------------------------------------

## 21. Các quyết định cần giữ ổn định trong MVP

  -----------------------------------------------------------------------
  Decision                Chosen approach         Revisit when
  ----------------------- ----------------------- -----------------------
  Product niche           Invoice-first           Có bằng chứng nhu cầu
                                                  loại tài liệu khác

  Architecture            Modular monolith +      Có nhu cầu
                          worker                  scale/ownership độc lập

  API                     REST                    Có nhu cầu rõ ràng khác

  Database                PostgreSQL              Có workload chứng minh
                                                  cần hệ khác

  Queue                   Redis + Celery          Có yêu cầu messaging
                                                  phức tạp hơn

  OCR                     Một provider trước      Evaluation cho thấy
                                                  chất lượng/chi phí
                                                  không đạt

  LLM                     Optional normalization  Có case cụ thể chứng
                                                  minh giá trị

  Storage                 S3-compatible object    Có yêu cầu
                          storage                 compliance/scale khác

  Status update           Polling                 Polling không còn đáp
                                                  ứng UX

  Deployment              Vercel + API/worker     Có tải hoặc yêu cầu vận
                          hosting                 hành mới
  -----------------------------------------------------------------------

Đây là các quyết định có thể thay đổi khi có dữ liệu thực tế. Không cần
thiết kế hệ thống để giải quyết trước mọi khả năng tương lai.

------------------------------------------------------------------------

## 22. Kết luận và thứ tự triển khai khuyến nghị

### Sản phẩm

**DocuFlow --- Invoice-first AI Document Processing.**

### Luồng MVP

``` text
Upload one invoice PDF
        |
        v
Extract invoice data
        |
        v
Normalize to canonical schema
        |
        v
Validate
        |
        v
Review and correct
        |
        v
Approve
        |
        v
Export CSV / JSON
```

### Kiến trúc

-   Next.js frontend.
-   FastAPI modular monolith.
-   PostgreSQL.
-   Redis + Celery worker.
-   Private object storage.
-   Azure Document Intelligence.
-   OpenAI API chỉ khi normalization cần thiết.

### Việc đầu tiên nên làm

Đừng bắt đầu bằng dashboard, multi-tenant enterprise features hay toàn
bộ database schema.

Hãy hoàn thành vertical slice nhỏ nhất:

1.  Upload một invoice PDF.
2.  Lưu file.
3.  Gửi file tới OCR provider.
4.  Nhận kết quả JSON.
5.  Map sang canonical invoice schema.
6.  Hiển thị kết quả trên một trang đơn giản.

Sau khi vertical slice này chạy ổn, bổ sung database persistence,
background worker, review, approval và export.

**Thành công của DocuFlow không nằm ở số lượng công nghệ được sử dụng.
Nó nằm ở việc người dùng có thể đưa một hóa đơn chưa có cấu trúc vào hệ
thống và nhận lại dữ liệu đủ tin cậy để kiểm tra, phê duyệt và sử
dụng.**

------------------------------------------------------------------------

## 23. Tài liệu tham khảo

Các tài liệu chính thức nên đọc trong quá trình triển khai:

-   Azure AI Document Intelligence --- Invoice model:
    https://learn.microsoft.com/azure/ai-services/document-intelligence/prebuilt/invoice
-   Azure AI Document Intelligence --- Documentation:
    https://learn.microsoft.com/azure/ai-services/document-intelligence/
-   Google Document AI --- Processor list:
    https://cloud.google.com/document-ai/docs/processors-list
-   FastAPI documentation: https://fastapi.tiangolo.com/
-   SQLAlchemy documentation: https://docs.sqlalchemy.org/
-   Alembic documentation: https://alembic.sqlalchemy.org/
-   Celery documentation: https://docs.celeryq.dev/
-   PostgreSQL documentation: https://www.postgresql.org/docs/
-   Next.js documentation: https://nextjs.org/docs
-   Playwright documentation: https://playwright.dev/docs/intro
-   Cloudflare R2 documentation: https://developers.cloudflare.com/r2/
