---
title: "Marketplace Product Data APIs: Auth Gates vs. Catalog Feeds"
description: "Official marketplace APIs aren't open catalog feeds. Verify Amazon affiliate rules, Lazada seller OAuth2 tokens, and Shopee shop scopes first."
canonical_url: "https://botslave.com/blog/marketplace-product-data-apis-authorization-scoped"
---

# Marketplace Product Data APIs: Auth Gates vs. Catalog Feeds

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-16T04:12:01.564Z  
> **Full Technical Research:** [Marketplace Product Data APIs: Auth Gates vs. Catalog Feeds](https://botslave.com/blog/marketplace-product-data-apis-authorization-scoped)

## Summary

Official marketplace APIs aren't open catalog feeds. Verify Amazon affiliate rules, Lazada seller OAuth2 tokens, and Shopee shop scopes first.

## Operational Checklist & Key Takeaways

- **Variant flattening.** A product list is mistaken for variant coverage. The documented variant call exists precisely because the product record is not the variant record.
- **Metric drift.** Views from the last 30 days and cumulative sales are placed in the same column. The values are real; the label is false.
- **Absence as zero.** A missing field or an unauthorized item is written as zero or blank without a status. This converts an access limit into a fake observation.
- **Scope inflation.** A single-shop result is presented as a marketplace sample. The documented request shape contradicts the claim.
- Amazon, [Creators API documentation](https://affiliate-program.amazon.com/creatorsapi/docs/), read 2026-11-16. Used for Associates enrollment, the 10-qualifying-sales requirement, the documented operations and the catalog-data description.
- Lazada Open Platform, [Product API documentation](https://open.lazada.com/apps/doc/doc?docId=108146&nodeId=10557), read 2026-11-16; page last updated 2024-07-19. Used for `GetProducts` and `GetProductItem`.

## Architecture & Playbook Outline

- The buyer problem: an API key is not a catalog
- What the first-party documentation actually gates
- The Access-Gate Matrix
- A synthetic worked example: one field list, three gates
- Five questions to settle before you sign
- A three-check pilot acceptance test
- Inputs, outputs and assumptions
- Failure modes that look like data problems
- Where this fits among the existing access and data-contract guides
- What to send for a scoped feasibility conversation
- Sources and dates
- Frequently Asked Questions

## Reference Snippets & Decision Tables

| Gate | Who must authorize | Documented evidence to check | Documented scope on the pages read | What the page does not establish |
|---|---|---|---|---|
| Amazon Creators API | Amazon Associates enrollment for the target marketplace, plus qualifying sales | Enrollment for the target marketplace; at least 10 qualifying sales in the past 30 days | Catalog search and lookup operations: `SearchItems`, `GetItems`, `GetVariations`, `GetBrowseNodes` | Seller order or private inventory access; eligibility for a specific account |
| Lazada Open Platform | The seller, through an OAuth2 authorization that yields an access token | Seller authorization; authorization code exchanged for an access token within half an hour | Seller business data such as product and order information; product-management APIs including `GetProducts` and `GetProductItem` | Marketplace-wide coverage beyond authorized sellers; app-approval criteria |
| Shopee Open Platform | A shop-scoped access token tied to partner credentials and a shop | `partner_id`, `access_token`, `shop_id`, `timestamp`, `sign`; eligible app types listed on the endpoint reference | Products in the shop; variants through `get_item_base_info` and `get_model_list`; metrics through `get_item_extra_info` | Access to other shops; approval criteria or rate limits |

| Requirement | Amazon Creators API | Lazada authorized seller | Shopee shop-scoped |
|---|---|---|---|
| Title and price | Documented catalog lookup operations; eligibility gate applies first | Documented product-management APIs under seller authorization | Documented product list and base info under a shop token |
| Variant stock | Not documented as seller inventory on the pages read | Seller product data is within the authorized scope, subject to the specific endpoint | Documented `get_model_list` for variant price and stock |
| Demand signal | Not documented as sales history on the pages read | Order data is seller business data, subject to authorization | `get_item_extra_info` views are last 30 days; sales are cumulative |
| Coverage expectation | Catalog search, not a seller's private inventory | The sellers who authorized the app | The shop named in the request |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Marketplace Product Data APIs: Auth Gates vs. Catalog Feeds](https://botslave.com/blog/marketplace-product-data-apis-authorization-scoped).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
