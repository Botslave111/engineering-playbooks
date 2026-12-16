---
title: "Pre-Pilot Crawl Audit: Policy Text vs Observed Enforcement"
description: "Before paying for a product-data crawl, audit what robots.txt, Content-Signal lines, terms and HTTP responses prove, and what still needs written permission."
canonical_url: "https://botslave.com/blog/pre-pilot-crawl-permission-audit"
---

# Pre-Pilot Crawl Audit: Policy Text vs Observed Enforcement

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-11T07:29:09.306Z  
> **Full Technical Research:** [Pre-Pilot Crawl Audit: Policy Text vs Observed Enforcement](https://botslave.com/blog/pre-pilot-crawl-permission-audit)

## Summary

Before paying for a product-data crawl, audit what robots.txt, Content-Signal lines, terms and HTTP responses prove, and what still needs written permission.

## Operational Checklist & Key Takeaways

- **A permitted-scope record.** The sources, routes, fields, variants, rate, freshness, retention and onward use that the record supports, each with its decision label.
- **A dated evidence log.** The robots and Content-Signal artifacts, terms references, observation timestamps and response evidence, stored so another reviewer can recheck them.
- **A stop-condition list.** The events that end or pause collection, including challenge responses, access changes and source-owner requests.
- **A feasibility memo.** A short statement of what can start now, what needs permission, what is unknown and what the pilot will not cover.
- RFC 9309, "Robots Exclusion Protocol," fetched 2026-11-11 — https://www.rfc-editor.org/rfc/rfc9309.html
- Cloudflare, "Content Signals Policy," published 2025-09-24, fetched 2026-11-11 — https://blog.cloudflare.com/content-signals-policy/

## Architecture & Playbook Outline

- The decision this audit supports
- What each artifact can and cannot establish
- Inputs to collect before the audit
- Parser checks: read the file the way a crawler would
- The audit record (original asset)
- Stop conditions and handling
- Failure and unknown handling
- What the completed audit hands to a pilot
- Limitations
- Scope a pre-pilot audit on your sample
- Sources

## Reference Snippets & Decision Tables

| Input | What to record | Why it matters |
| --- | --- | --- |
| Sample source URLs | Exact URLs for product, variant, category and edge pages | A template hides the routes where rules and behavior change |
| robots.txt artifact | Response body, HTTP status, final URL, fetch time and a hash | A quoted rule without a date and status cannot be rechecked |
| Content-Signal lines | Machine-readable lines and comment text, quoted separately | The comment is ignored by crawlers; the machine-readable line is the signal |
| Terms artifact | The version supplied by the buyer, with its source and date | A login-gated page or another locale may not be the contract in force |
| Crawler identity | User-agent, contact and declaration method | The rules must be matched against the identity that will actually collect |
| Permitted observations | Timestamps, URLs, status, relevant headers and a body hash for a small sample | Observed enforcement is evidence only inside the buyer's authorization |
| Authenticated scope | Account, role, written scope and expiry, only if authorized | Credentials change both what is visible and what the source expects |
| Intended use | Fields, variants, volume with unit, freshness, retention and onward sharing | "Crawl the catalog" is not a scope |

| Field | Content | Illustrative value |
| --- | --- | --- |
| `record_id` | Stable identifier for this source and use | `SRC-001-PRODUCT-FEED-v1` |
| `source` | Exact source URL or source name | `https://example-source.test/catalog` |
| `artifact_type` | robots, Content-Signal, terms, observation or contract | `robots.txt` |
| `fetched_at` | Date and time the artifact was read | `2026-11-11T09:00:00Z` |
| `http_status` | Status returned for that artifact | `200` |
| `crawler_identity` | User-agent and contact to be used | `buyer-crawler/1.0 (+contact)` |
| `matched_groups` | Groups that match the crawler identity | `User-agent: *` (two groups) |
| `quoted_rule` | The exact line or clause relied on | `Disallow: /cart` |
| `content_signal` | Machine-readable signal line, if any | `search=yes,ai-train=no,use=reference` |
| `terms_reference` | Clause or section supplied by the buyer | `Terms v3, section 4` |
| `intended_use` | Fields, volume, rate, freshness and retention | `price, stock; 5k products/day; 24h` |
| `decision` | One label from the decision table | `PERMISSION_NEEDED` |
| `decision_basis` | The observation or gap that produced the label | `Terms silent on automated collection` |
| `owner` | Person accountable for the decision | `Data lead` |
| `review_by` | Date the record expires or must be rechecked | `2026-12-11` |

| Decision | Use when | Evidence required | Next action |
| --- | --- | --- | --- |
| `ALLOWED` (bounded) | The artifacts reviewed contain no prohibition for the exact fields, rate and use; the buyer's own authorization covers the scope; and no unresolved conflict remains | Quoted artifact lines with dates, buyer authorization reference, intended-use record | Proceed only inside the recorded limits and re-audit on change. Legal review remains separate |
| `PERMISSION_NEEDED` | An artifact is silent, ambiguous or conflicting on a use the pilot needs, or the buyer cannot show authorization | The specific gap or conflict, quoted | Ask the source owner in writing for fields, rate, retention and onward use; do not start |
| `STOP` | A reviewed artifact disallows the route or use, or a stop condition fires | Quoted rule or observed event with a timestamp | Remove the route or source from scope and escalate. Do not engineer around it |
| `UNKNOWN` | Evidence is missing, unreadable, stale or untested, or the robots fetch failed in a way the RFC treats conservatively | What is missing and why it matters | Treat as permission-needed for planning; collect the evidence or drop the route |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Pre-Pilot Crawl Audit: Policy Text vs Observed Enforcement](https://botslave.com/blog/pre-pilot-crawl-permission-audit).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
