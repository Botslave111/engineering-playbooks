---
title: "Product JSON-LD: Audit the Offer Before You Trust It"
description: "Audit product JSON-LD offer fields before trusting a catalog feed: price kinds, precedence, visible-page conflicts, availability and a reusable field record."
canonical_url: "https://botslave.com/blog/product-json-ld-offer-audit"
---

# Product JSON-LD: Audit the Offer Before You Trust It

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-10T01:53:39.625Z  
> **Full Technical Research:** [Product JSON-LD: Audit the Offer Before You Trust It](https://botslave.com/blog/product-json-ld-offer-audit)

## Summary

Audit product JSON-LD offer fields before trusting a catalog feed: price kinds, precedence, visible-page conflicts, availability and a reusable field record.

## Operational Checklist & Key Takeaways

- The observation has a timestamp and a reproducible capture method.
- The product identity is explicit, including variant scope.
- The price kind is labelled, and the encoding location is recorded.
- The precedence applied is stated, and it matches the documented rule for the consumer in question — or the difference is recorded as an open question.
- The encoded value agrees with what a reader can see on the page.
- The availability value is recorded separately from any claim about freshness.

## Architecture & Playbook Outline

- What product markup can and cannot establish
- The three price kinds and the documented precedence
- Why the extracted price disagrees with the visible page
- Original asset: the offer-field audit record
- Acceptance checks before a pilot
- Failure handling and tradeoffs
- What to ask a supplier before accepting the route
- Sources checked
- Scope an offer audit on your sample

## Reference Snippets & Decision Tables

| Field | What to record | Why it decides something |
|---|---|---|
| Source URL | Exact product URL observed | Makes the observation reproducible |
| Observation time | UTC timestamp and capture method | Separates a current observation from a stale one |
| Product identity | `sku` if present, product name, variant scope | Prevents an offer being attributed to the wrong item |
| Offer count on page | Number of `Offer` objects and whether nested or individual | Exposes first-offer extraction errors |
| Price value and currency | Extracted value exactly as encoded | Preserves the raw observation before interpretation |
| Price kind | Active, strikethrough or member | Prevents comparing unlike prices |
| Encoding location | `offers.price` or `offers.priceSpecification` | Shows which documented precedence rule applies |
| `priceType` and member tier | Present or absent, value if present | Flags specifications Google documents as ignored |
| Precedence applied | The rule used and the resulting value | Makes the extraction decision explicit |
| Visible-page check | Visible price, match or conflict | Tests the true-representation requirement |
| Availability | Encoded value, visible label, match or conflict | Records agreement, not assumed freshness |
| Page focus | Single product, variants of one product, or other | Tests documented rich-result scope |
| Price greater than zero | Yes or no | Tests a documented merchant-listing condition |
| Decision | Accept, hold, or require feed or rendered-page observation | Converts evidence into a commercial action |
| Owner and next check | Reviewer, date, unresolved question | Prevents an unresolved row being forgotten |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Product JSON-LD: Audit the Offer Before You Trust It](https://botslave.com/blog/product-json-ld-offer-audit).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
