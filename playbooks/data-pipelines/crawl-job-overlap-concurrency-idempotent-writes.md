---
title: "Crawl Job Overlap: Concurrency Control and Idempotent Writes"
description: "When a scheduled crawl overruns, the next run can duplicate records and hit rate limits. A buyer's contract for overlap policy, leases and idempotent upserts."
canonical_url: "https://botslave.com/blog/crawl-job-overlap-concurrency-idempotent-writes"
---

# Crawl Job Overlap: Concurrency Control and Idempotent Writes

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-11-26T02:56:16.055Z  
> **Full Technical Research:** [Crawl Job Overlap: Concurrency Control and Idempotent Writes](https://botslave.com/blog/crawl-job-overlap-concurrency-idempotent-writes)

## Summary

When a scheduled crawl overruns, the next run can duplicate records and hit rate limits. A buyer's contract for overlap policy, leases and idempotent upserts.

## Operational Checklist & Key Takeaways

- RFC 6585, "Additional HTTP Status Codes," https://www.rfc-editor.org/rfc/rfc6585.html, fetched 2026-11-26. Supports the 429 definition, the possibility of `Retry-After`, and the note that servers are not required to use 429.
- Botslave, "Blocked Crawl Triage: Classify the Response Before You Buy a Fix," https://botslave.com/blog/blocked-crawl-triage-response-classification, fetched 2026-11-26. Supports the buyer actions for 403 and 429 and the separation of response classes.
- [Product Availability Data: What 'In Stock' Hides Before You Buy a Feed](https://botslave.com/blog/product-availability-data-state-contract)
- [Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records](https://botslave.com/blog/product-data-quality-monitoring)

## Architecture & Playbook Outline

- The failure is a race between schedule and runtime
- Admission policy: decide what happens when the next run is due
- Ownership: a lease and an epoch, not a boolean
- Idempotent writes: the natural key is the contract
- Failure handling: stop, verify, then retry
- Original asset: a scheduled-crawl overlap pack
- A worked example (illustrative)
- What this design does not prove
- A buyer checklist before signing
- How to scope a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Policy | What happens | Best fit | What the buyer gives up |
| --- | --- | --- | --- |
| Skip while active | The next run is recorded as skipped or delayed; the active run continues | The source has a hard budget and duplicate work is worse than a late refresh | Freshness for the skipped window |
| Replace the active run | The new run takes over; the old run is cancelled or allowed to finish without writing | The old run is known to be stuck and a newer observation is more valuable | Work already done by the old run, and a clean audit trail unless the cancellation is recorded |
| Queue the next run | The new run waits for the active run to finish, then starts | The work is mandatory and a late completion is acceptable | Latency and the risk of a growing queue |
| Shard by partition | The next run takes a different slice; overlapping slices are prevented by key | The catalog can be partitioned and the source budget is shared | Simplicity; a global "latest" view needs a merge step |

| Field | Purpose | Design question the buyer must answer |
| --- | --- | --- |
| `run_id` | Stable identifier for one attempt | Is a retry a new run or the same run with a new attempt? |
| `job_name` | The logical crawl, not the worker | Which jobs are allowed to share a lease key? |
| `window_start`, `window_end` | The data window this run is responsible for | Is the window the schedule slot or the observation time? |
| `lease_key` | The unit of mutual exclusion | Is it the whole source, a partition, or a route group? |
| `owner` | Worker or process identity | Can the owner be traced to a person or a deployment? |
| `epoch` | Fencing token for writes | Does every write path carry it? |
| `lease_expires_at` | When the claim becomes reclaimable | How long can a healthy worker pause before it loses the claim? |
| `heartbeat_at` | Last renewal | How quickly should an operator see a stalled run? |
| `status` | `running`, `succeeded`, `failed`, `skipped_overlap`, `abandoned` | Is a skip distinguishable from a failure? |
| `input_partition` | Pages, IDs or shard range | Can two runs claim disjoint work without sharing a lease? |
| `planned_count`, `written_count`, `rejected_count` | Auditable counts | Which count proves the run did what it claimed? |

| Output | Natural key | Repeated write should | Why |
| --- | --- | --- | --- |
| Current product state | `(source, product_id, variant_id)` | Update the mutable fields and the `observed_at` timestamp | The current state has one row per variant, not one per run |
| Price/availability history | `(source, product_id, variant_id, window_start)` | Do nothing if the window already has an observation; otherwise insert | A re-run of the same window must not create a second observation |
| Run ledger | `run_id` | Do nothing on duplicate `run_id`; update status only through a defined transition | The ledger is an audit record, not a mutable count |
| Delisted items | `(source, product_id, variant_id, delisted_at)` | Insert once; do not delete the current row on a transient 404 | A missing page is not proof of delisting |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Crawl Job Overlap: Concurrency Control and Idempotent Writes](https://botslave.com/blog/crawl-job-overlap-concurrency-idempotent-writes).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
