# Case Studies

Worked high level design problems, applied end to end. Each one follows the steps of the [interview template](../00-interview-playbook/01-interview-template.md).

## Contents

- [URL Shortening System](./01-url-shortening-system.md)
- [OCR File Processing System](./02-ocr-file-processing-system.md)
- [Sensor Data Analytics](./03-sensor-data-analytics.md)

## Practice backlog

- Uber: Geospatial indexes, location updates at scale, matching riders and drivers, map matching
- YouTube: Video upload and transcoding pipelines, CDN delivery, segmented streaming
- News feed: Fan-out on write vs on read, the celebrity problem, ranking, feed caches
- Chat application: WebSockets, message ordering, delivery receipts, presence, offline delivery
- Ticket booking: Seat holds with expiry, contention on hot events, virtual waiting rooms, idempotent checkout
- Payment system: Idempotency keys, double-entry ledger, reconciliation, failures at external providers
- File storage and sync: Chunking, deduplication, sync conflicts, metadata vs blob storage
- Web crawler: URL frontier, politeness, deduplication, distributed fetching
- Search autocomplete: Prefix indexes, popularity ranking, caching, tight latency budgets
- Top K leaderboard: Stream aggregation, approximate counting, sorted sets, time windows
- Distributed counter: Sharded counters, eventual consistency, conflict resolution
- Distributed rate limiter: Token bucket and sliding windows, shared counters, fail-open vs fail-closed
- Notification service: Queues, push providers, delivery guarantees, user preferences
