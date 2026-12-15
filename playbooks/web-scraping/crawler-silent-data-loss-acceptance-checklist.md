---
title: "Why Your Crawler Returns 200 and Still Loses Data: A Buyer's Acceptance Checklist"
description: "A practical acceptance checklist for rate-limited crawl delivery: 429 and Retry-After handling, adaptive throttling, robots.txt boundaries, and how to prove completeness before you pay."
canonical_url: "https://botslave.com/blog/crawler-silent-data-loss-acceptance-checklist"
---

# Why Your Crawler Returns 200 and Still Loses Data: A Buyer's Acceptance Checklist

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-10T12:51:25.385Z  
> **Full Technical Research:** [Why Your Crawler Returns 200 and Still Loses Data: A Buyer's Acceptance Checklist](https://botslave.com/blog/crawler-silent-data-loss-acceptance-checklist)

## Summary

A practical acceptance checklist for rate-limited crawl delivery: 429 and Retry-After handling, adaptive throttling, robots.txt boundaries, and how to prove completeness before you pay.

## Operational Checklist & Key Takeaways

- 18 `NOT_DISCOVERED` / `NOT_REQUESTED` — the run never requested them.
- 14 `PARSE_EMPTY` — a response existed, but parsing produced no record.
- 6 `DELIVERY_OMITTED` — a record was parsed but did not appear in the final file.
- 2 `UNKNOWN` — the ledger cannot reconstruct whether these IDs were requested, parsed or delivered.
- Total absent: 18 + 14 + 6 + 2 = 40.
- MDN Web Docs, "429 Too Many Requests", https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429 — fetched 2026-11-10. Supports the definition of 429, the `Retry-After` header, and the variation in rate-limit scope.

## Architecture & Playbook Outline

- A response is not a record
- Where completeness breaks between request and file
- The acceptance record: a schema for completeness
- Worked example: 1,000 expected records, 960 delivered
- A checklist to use before payment
- Failure handling, tradeoffs and unknowns
- Prove the gap before you pay for the fix
- Sources

## Reference Snippets & Decision Tables

| Field | What it records | Why it matters |
| --- | --- | --- |
| `delivery_id` and run window | Identifier and start/end time | Makes the record reproducible |
| `permitted_scope` | Who approved which sources, fields, rate and use | Permission is not inferred from robots.txt |
| `expected_set_source` | The reference used to build the denominator | Completeness needs an independent list |
| `expected_unique_ids` | Count of unique expected records | Rows are not records; variants need a rule |
| `requested_ids` | Expected IDs actually requested | Separates discovery gaps from delivery gaps |
| `responses_by_status` | Counts for 200, 429, other 4xx and 5xx | A 429 count is not a completeness proof |
| `retry_after_observed` | Values seen and waits applied | Shows whether the signal was honored |
| `parse_attempts` and `parse_empty` | Responses that produced no usable record | A response can exist and still yield nothing |
| `delivered_unique_ids` | Unique IDs present in the final file | The only number that supports payment |
| `gap_reasons` | Counts per controlled reason, plus UNKNOWN | Every expected ID gets one terminal status |
| `field_completeness` | Required fields present per delivered row | Row presence is not row usability |
| `decision` and rationale | Accept, hold, rescope or reject, with date | Turns evidence into a commercial act |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Why Your Crawler Returns 200 and Still Loses Data: A Buyer's Acceptance Checklist](https://botslave.com/blog/crawler-silent-data-loss-acceptance-checklist).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
