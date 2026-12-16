---
title: "Catalog Crawl Redirects: Identity, Coverage and Acceptance"
description: "Why 301, 302 and 307 redirects can drop or duplicate catalog rows in recurring crawls, and what to verify before accepting a delivery."
canonical_url: "https://botslave.com/blog/catalog-crawl-redirects-identity-coverage"
---

# Catalog Crawl Redirects: Identity, Coverage and Acceptance

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-11T08:35:01.930Z  
> **Full Technical Research:** [Catalog Crawl Redirects: Identity, Coverage and Acceptance](https://botslave.com/blog/catalog-crawl-redirects-identity-coverage)

## Summary

Why 301, 302 and 307 redirects can drop or duplicate catalog rows in recurring crawls, and what to verify before accepting a delivery.

## Operational Checklist & Key Takeaways

- **Requested URL**: what was asked for, including the seed from discovery.
- **Final URL**: where the permitted request ended, plus the hop evidence.
- **Product key**: what the dataset means by “one product”, including variant rules.
- Show a redirect map from a past run with statuses, hops, final URLs and duplicate groups. Redaction is fine.
- What is the deduplication key, and at what moment is it written?
- How is a permanent move distinguished from a temporary one before identity is rewritten?

## Architecture & Playbook Outline

- A redirect moves a request, not a product
- Three ways a redirect chain breaks a catalog run
- Separate crawl identity from product identity
- The Redirect Identity Record: an original schema
- Worked example: 500 seed URLs, 476 accepted products
- A pre-acceptance checklist for redirect-heavy deliveries
- Build or buy, before the next migration
- Inputs that make a feasibility conversation useful
- Sources

## Reference Snippets & Decision Tables

| Field | Records | Why it matters |
| --- | --- | --- |
| `run_id`, `window_start`, `window_end` | Run identity and permitted collection window | Makes the delivery reproducible |
| `seed_url` | The URL as discovered | Preserves provenance |
| `seed_source` | Listing page, sitemap, export or manual list | Explains coverage boundaries |
| `http_status_chain` | Ordered status codes, for example `301 -> 302 -> 200` | Separates permanent, temporary and revalidation |
| `location_raw` | Each `Location` value exactly as received | Stops normalisation hiding a bad hop |
| `hop_count` | Number of redirects followed | Makes the cap auditable |
| `final_url` | Absolute URL actually parsed | The only URL whose content was read |
| `chain_outcome` | `resolved`, `loop`, `hop_cap`, `missing_location`, `js_or_meta`, `interstitial` | A controlled vocabulary for exceptions |
| `product_key` | Normalised key defined by the data contract | The grain of acceptance |
| `variant_key` | Variant attributes when variants are in scope | Prevents parent-page collapse |
| `parse_status` | `parsed`, `no_key`, `key_mismatch`, `empty_fields` | Separates transport success from content success |
| `content_hash` | Hash of the parsed record | Detects silent change between runs |
| `supersedes` | Prior final URL or record for the same key | Builds chain history |
| `exception_reason` | Short human-readable cause | Turns a mystery into a work item |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Catalog Crawl Redirects: Identity, Coverage and Acceptance](https://botslave.com/blog/catalog-crawl-redirects-identity-coverage).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
