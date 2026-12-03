---
title: "OCR file processing system"
concepts:
  - asynchronous-job-processing
  - presigned-uploads
  - page-level-fan-out
  - queue-based-autoscaling
  - dead-letter-queues
  - idempotent-workers
related:
  - 00-interview-playbook/01-interview-template.md
  - 03-data-storage/11-object-storage.md
  - 05-messaging-and-processing/01-messaging-patterns.md
  - 02-scalability-and-reliability/02-scalability.md
---

# OCR file processing system

Design a system that extracts text from about 100,000 PDF files per hour using OCR. Some PDFs are native (they already contain a text layer), and some are scanned (every page is an image that has to be recognized).

This walkthrough follows the steps of the [interview template](../00-interview-playbook/01-interview-template.md). It is a pipeline-shaped problem, so it uses the optional data flow step.

## 1. Requirements

### Functional requirements

- Users should be able to upload a PDF for text extraction
- Users should be able to check the status of a processing job
- Users should be able to retrieve the extracted text, with a confidence score per page
- Users should be able to get notified when a job finishes (optional, confirm with the interviewer)

Out of scope: formats other than PDF, image processing beyond text extraction, document classification, and synchronous processing (the caller never waits on OCR inside one HTTP request).

### Non-functional requirements

- The system should sustain 100,000 files per hour, and absorb peaks of 500,000 files per hour during business hours
- The system should finish a typical file within 2 to 5 minutes of upload, measured at p95
- The system should never lose an uploaded file or a completed result (durability over availability for stored data)
- The system should keep cost per page low, because OCR compute is the dominant cost
- Status reads may lag by a few seconds (eventual consistency is acceptable)

Working assumptions: files are 1 MB to 100 MB, about 10 MB and 10 pages on average. OCR on a scanned page takes about 4 to 5 seconds of CPU, so a typical scanned file takes about 45 seconds. Text extraction from a native page takes milliseconds.

### Capacity estimation

Two numbers change the design here: how many workers are needed, and how much storage grows.

```plaintext
arrival rate      100,000 files / hour     = ~28 files / second     (peak ~139 / second)

workers needed    files per hour x seconds per file / 3,600
  all scanned     100,000 x 45 / 3,600     = ~1,250 concurrent OCR slots
  peak            500,000 x 45 / 3,600     = ~6,250 concurrent OCR slots
  40% native      100,000 x (0.6 x 45 + 0.4 x 2) / 3,600  = ~770 slots

storage           100,000 x 10 MB          = ~1 TB / hour of originals  = ~24 TB / day
extracted text    ~50 KB of text per file  = ~5 GB / hour                = ~120 GB / day
```

What this tells us:

- **Compute is the problem, not request handling.** Twenty-eight uploads per second is trivial for an API tier. Over a thousand busy OCR workers is not. The design is a work queue and an elastic worker pool
- **The native fast path is worth a lot.** If 40% of files have a text layer, skipping OCR for them cuts the worker fleet by about 40%
- **Originals dominate storage.** About 9 PB per year if everything is kept, so lifecycle rules to cheaper storage classes matter more than how the text is stored
- **The 1,250 figure assumes zero backlog.** Allowing a backlog of a few minutes (still within the latency target) lets a smaller fleet absorb short bursts, and autoscaling covers the sustained peak

## 2. Core entities

- **Job**: One uploaded document and its processing state (`awaiting_upload`, `queued`, `processing`, `completed`, `failed`)
- **Page**: One page of a job, the unit of OCR work, with its own state and attempt count
- **Result**: The extracted text and confidence for a page, and the assembled text for the whole job

## 3. API or system interface

Uploads go straight to object storage through a presigned URL, so 10 to 100 MB files never pass through the API servers (see [presigned URLs](../03-data-storage/11-object-storage.md#presigned-urls)). Processing is asynchronous, so the job is modeled as a [long-running operation](../01-communication/06-rest-api.md#long-running-operations).

```plaintext
POST /v1/jobs                       Idempotency-Key: <client generated>
  body:    { "fileName": "contract.pdf", "sizeBytes": 10485760,
             "priority": "standard", "callbackUrl": "https://..." (optional) }
  202 Accepted
  Location: /v1/jobs/job_7f3a
  body:    { "jobId": "job_7f3a", "status": "awaiting_upload",
             "uploadUrl": "<presigned PUT URL, valid 15 minutes>" }

PUT <uploadUrl>                     client uploads the PDF directly to object storage

GET /v1/jobs/{jobId}
  200 OK   { "status": "processing", "pagesTotal": 12, "pagesDone": 7 }

GET /v1/jobs/{jobId}/result
  200 OK   { "pages": [ { "page": 1, "text": "...", "confidence": 0.97 }, ... ] }
           (large results return a presigned download URL instead of an inline body)
```

- The idempotency key makes a retried `POST` return the same job instead of creating a second one
- The webhook, when requested, is a signed `POST` to `callbackUrl` on completion or failure, so the receiver can verify it came from us (see [request signing](../07-security/04-api-security.md#request-signing-with-hmac))
- Files over a size threshold use [multipart upload](../03-data-storage/11-object-storage.md#multipart-upload) so a failed transfer resumes instead of restarting

## 4. Data flow

1. The client creates a job and uploads the PDF to object storage
2. The object-created event marks the job `queued` and starts validation
3. Validation rejects corrupt, encrypted, or oversized files, and counts the pages
4. The splitter checks each page for a text layer and enqueues one task per page
5. Workers extract text directly for native pages, and rasterize and OCR scanned pages
6. Each page result is written to object storage and the page is marked done
7. When the last page finishes, an assembler joins the pages into the final result
8. The job is marked `completed`, the text is indexed for search, and the client is notified

## 5. High-level design

```mermaid
graph LR
    C[Client] -->|POST /v1/jobs| API[Job API]
    API --> DB[(Jobs and pages DB)]
    C -->|PUT presigned URL| OS[(Object storage<br/>originals and results)]
    OS -->|object created event| SP[Validator and splitter]
    SP --> DB
    SP -->|one task per page| Q[[Page queue]]
    Q --> W1[OCR worker pool]
    Q --> W2[Native text worker pool]
    W1 -->|page result| OS
    W2 -->|page result| OS
    W1 -->|mark page done| DB
    W2 -->|mark page done| DB
    DB -->|last page done| AQ[[Assemble queue]]
    AQ --> AS[Assembler]
    AS --> OS
    AS -->|job completed event| N[Notifier and search indexer]
    C -->|GET status and result| API
```

- **Object storage** holds the originals and every result file. It is durable, cheap, and has no practical size limit
- **The jobs database** (Postgres is enough) holds the small, transactional state: jobs, pages, attempts, and timestamps

```plaintext
jobs    job_id (PK), owner_id, status, pages_total, pages_done, priority,
        original_key, result_key, created_at, completed_at

pages   job_id + page_no (PK), kind (native | scanned), status, attempts,
        result_key, confidence
```

- **A work queue with per-message acknowledgement** (SQS or RabbitMQ style) fits better than a log like Kafka here. Page tasks have uneven cost, so each message should be retried on its own, and a slow page should not block the pages behind it in a partition. See [competing consumers](../05-messaging-and-processing/01-messaging-patterns.md#competing-consumers)
- **Two worker pools** run on different hardware. OCR workers need CPU or GPU, and native text extraction is cheap and fast

This version already works end to end. The deep dives make it fast, cheap, and resilient.

## 6. Deep dives

### Fan-out per page and reassembly

Splitting a document into page tasks is what makes the latency target achievable. A 200-page scanned file processed whole takes about 15 minutes on one worker. Split into pages, it finishes in roughly the time of its slowest page.

```plaintext
job_7f3a (12 pages)
   |
   +--> page 1 task --> worker --> results/job_7f3a/page-001.json --+
   +--> page 2 task --> worker --> results/job_7f3a/page-002.json --+
   |    ...                                                          +--> pages_done == pages_total
   +--> page 12 task --> worker --> results/job_7f3a/page-012.json -+        |
                                                                              v
                                                                   assemble task (exactly one)
```

The hard part is knowing when the last page finishes, exactly once. Each worker marks its page done with a conditional update (`status = 'done' WHERE status != 'done'`), and only increments `pages_done` when that update changed a row. The worker whose increment makes `pages_done` equal `pages_total` enqueues the assemble task. Because the increment happens only on a real state change, a redelivered page cannot count twice.

### Native PDF fast path

Many PDFs are born digital and already contain text. Extracting it takes milliseconds and is exact, while OCR takes seconds and is approximate.

- Detect per page, not per file. Scanned contracts often have a native cover page, and native reports often embed scanned appendices
- Route native pages to the cheap pool and scanned pages to the OCR pool
- With 40% native files, the estimate above drops from about 1,250 to about 770 OCR slots

### Autoscaling workers on queue depth

CPU utilization is a poor scaling signal for queue workers, because a busy worker is always at 100%. Scale on the backlog instead (see [autoscaling](../02-scalability-and-reliability/02-scalability.md#autoscaling)).

```plaintext
target workers = clamp( backlog x avg seconds per task / target drain seconds , min, max )

example: 1,000 queued page tasks x 4.5 s / 30 s drain target = 150 workers
```

- Watch the **age of the oldest message** as well as the count. It is the number that maps directly to the latency target
- Keep a minimum pool warm, because new workers need time to boot and load OCR models
- Scale in slowly, with a cooldown, and let a worker finish its current task before it stops
- Cap the maximum so a flood of uploads cannot run up an unbounded bill

### Retries, poison files, and the dead letter queue

- **Transient failures** (a worker crash, a timeout, a lost spot instance) are handled by the queue itself. An unacknowledged message becomes visible again after its visibility timeout and goes to another worker
- **Poison pages** fail every time: a corrupt image, a page that crashes the OCR engine, or one that runs out of memory. After a fixed number of attempts (three is typical), the task moves to a [dead letter queue](../05-messaging-and-processing/01-messaging-patterns.md#dead-letter-queue-dlq) instead of blocking the pool
- **Poison files** are caught earlier where possible. Validation rejects encrypted PDFs, files over the size limit, and absurd page counts before any work is queued
- A job with dead-lettered pages finishes as `completed` with those pages flagged, or as `failed`, depending on what the product prefers. Either way the client is told, and an operator can inspect and replay the dead letter queue after a fix

### Idempotent processing

The queue delivers at least once, so every page can be processed twice. Each step is designed so that a duplicate is harmless (see [idempotent consumer](../05-messaging-and-processing/01-messaging-patterns.md#idempotent-consumer)).

- Page results are written to a deterministic key (`results/{jobId}/page-{n}.json`), so a second write overwrites the first with the same content
- Page completion is a conditional state change, so it is counted once
- The assembler checks the job status before writing, and does nothing if the job is already `completed`
- Notifications carry the job ID, so receivers can drop duplicates

### Priority lanes

A customer backfilling two million archived files should not delay someone waiting on a single upload.

- Use separate queues per lane (for example `interactive` and `bulk`), and give each lane its own worker share, or let workers poll the interactive queue first
- Cap each customer's share of the bulk lane so one large tenant cannot starve the others (see [multi-tenancy](../06-architecture-patterns/07-multi-tenancy.md))
- Small files can default to the interactive lane, because they finish fast and users tend to wait for them

### Cost control

OCR compute dominates the bill, so cost is a design dimension, not an afterthought.

- **Engine choice**: An open-source CPU engine is cheap per page and easy to scale. A GPU model is faster and more accurate on hard scans but needs batching to keep the GPU busy. A managed OCR API removes operations entirely, at the highest price per page. Many systems mix them, with the expensive engine only for pages where the cheap one reports low confidence
- **Spot instances**: Page tasks are short and idempotent, so losing a worker only causes a redelivery. That makes the OCR pool an ideal fit for spot or preemptible capacity, at a large discount
- **Storage lifecycle**: Move originals to an infrequent-access class after a few weeks and to archive after a few months. At about 24 TB per day, this saves more than any database tuning (see [storage classes](../03-data-storage/11-object-storage.md#storage-classes-and-lifecycle))
- **Skip work**: The native fast path, and deduplicating identical uploads by content hash, avoid paying for OCR twice

### Search over extracted text

Retrieving text by job ID is a simple object read. Searching across all extracted text ("find every contract that mentions this clause") needs an index. The job-completed event feeds an indexer that writes the text into a [search engine](../03-data-storage/09-search-engines.md). The index is derived data, so it can be rebuilt from the result files at any time.

### Observability

The signals that tell you the pipeline is healthy (see [observability](../02-scalability-and-reliability/12-observability.md)):

- **Throughput**: Pages completed per minute, by lane and by page kind
- **Latency**: Time from upload to completion at p50 and p95, and the age of the oldest queued task
- **Errors**: Retry rate, dead letter queue depth, and failure reasons
- **Quality**: The distribution of OCR confidence, which catches a bad engine release that still "succeeds"
- **Cost**: Worker count over time and cost per thousand pages

## Key takeaways

- Lead with the capacity math: request rate is trivial, but about 1,250 busy OCR workers is the real problem, so the design is a work queue plus an elastic worker pool
- Uploads go directly to object storage through presigned URLs, and the job is an asynchronous resource with `202 Accepted`, a status endpoint, and an optional webhook
- Fan out per page for latency, and use a conditional update so exactly one worker triggers assembly
- Detect native pages and skip OCR for them, because it is the biggest cost lever
- Scale on backlog and the age of the oldest message, not on CPU
- Delivery is at least once: deterministic result keys and conditional state changes make duplicates harmless, and poison pages go to a dead letter queue after a few attempts
- Separate interactive and bulk lanes so a backfill cannot delay a user waiting on one file
