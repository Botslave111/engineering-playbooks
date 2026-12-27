---
title: "Fetch vs Rendered Product Data: How to Audit Parity Gaps"
description: "Separate raw HTML, JS-rendered captures, and delivered records before judging a data vendor. Use this parity acceptance test to diagnose missing fields."
canonical_url: "https://botslave.com/blog/fetch-vs-rendered-product-data-parity"
---

# Fetch vs Rendered Product Data: How to Audit Parity Gaps

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-09T13:23:38.222Z  
> **Full Technical Research:** [Fetch vs Rendered Product Data: How to Audit Parity Gaps](https://botslave.com/blog/fetch-vs-rendered-product-data-parity)

## Summary

Separate raw HTML, JS-rendered captures, and delivered records before judging a data vendor. Use this parity acceptance test to diagnose missing fields.

## Operational Checklist & Key Takeaways

- [Google Search Central: Dynamic rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering), fetched 2026-11-09. Dynamic rendering described as a workaround; other search engines may ignore JavaScript.
- [web.dev: Rendering on the web](https://web.dev/articles/rendering-on-the-web), fetched 2026-11-09. Definitions of server-side rendering, client-side rendering and hydration; disabling JavaScript as a static-rendering test.
- [Botslave services](https://botslave.com/services), fetched 2026-11-09. Public description of extraction from approved sources and delivery as CSV, JSON or a scoped recurring feed with gaps and exceptions made visible.

## Architecture & Playbook Outline

- The buyer problem: visible in a browser, unusable in the file
- The commercial cost of an unclassified gap
- Why rendering changes what "the page" means
- Four explanations behind a parity gap
- Original asset: the parity acceptance ledger
- How to run the test without creating new confounders
- Worked example (synthetic)
- Tradeoffs, unknowns and how to validate a pilot
- What to ask before signing
- Sources checked
- Turn the decision into a scoped pilot
- Frequently Asked Questions

## Reference Snippets & Decision Tables

| Column | What to record | Why it matters |
|---|---|---|
| Sample ID | Stable ID for the sampled item | Makes re-tests comparable |
| Authorized source URL | The page the buyer is permitted to review | Separates evidence from hearsay |
| Product or variant identifier | The exact item and variant compared | Prevents variant-mixing errors |
| Required field | Field name as defined in the contract | Keeps optional fields out of pass or fail |
| Requirement level | Required, conditional or optional | Stops a nice-to-have failing a pilot |
| Frozen context | Locale, currency, session state, consent and selected variant | Makes the comparison reproducible |
| Raw capture | Present or absent, value, timestamp and evidence reference | Records the first artefact |
| Rendered capture | Present or absent, value, timestamp and evidence reference | Records the second artefact |
| Delivered value | Present or absent, value and source file reference | Records what the supplier actually shipped |
| Classification | One of the four explanations or unresolved | Converts a gap into a next action |
| Decision | Pass, hold or reject | Produces an auditable acceptance call |
| Owner and next action | Who resolves the row and by when | Prevents an unowned "known issue" |

| Decision | Rule (proposed, to be negotiated in the pilot) |
|---|---|
| **Pass** | Every required field either matches the agreed reference under the frozen context, or its absence is classified as an accepted source-rendering constraint or documented scope exclusion. |
| **Hold** | Rows are unresolved, context was not frozen, or a supplier extraction defect is identified and the supplier is given one re-run on the same sample after a stated fix. |
| **Reject** | Required fields are present in a permitted capture under the frozen context but are repeatedly absent or wrong in delivery, or the supplier cannot show how its capture was produced within the permitted scope. |

| Sample | Field | Raw | Rendered | Delivered | Classification | Decision |
|---|---|---|---|---|---|---|
| SKU-A | Price | Absent | Present | Absent | Source-rendering constraint | Hold pending scope decision |
| SKU-B | Pack size | Present | Present | Wrong value | Supplier extraction defect | Hold for correction |
| SKU-C | Variant price | Absent | Absent until variant selected | Absent | Context mismatch (variant not frozen) | Hold and re-capture |
| SKU-D | Availability label | Present | Present | Present and equal | Parity confirmed | Pass |
| SKU-E | Promotional price | Absent | Present | Absent | Reference ambiguity: interaction required | Hold for contract review |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Fetch vs Rendered Product Data: How to Audit Parity Gaps](https://botslave.com/blog/fetch-vs-rendered-product-data-parity).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
