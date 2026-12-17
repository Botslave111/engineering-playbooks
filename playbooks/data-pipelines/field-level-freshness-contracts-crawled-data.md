---
title: "Field-Level Freshness Contracts for Crawled Data"
description: "Daily crawl is not a data contract. How HTTP freshness, Age and lastmod semantics differ per field, and how to specify and measure per-field freshness."
canonical_url: "https://botslave.com/blog/field-level-freshness-contracts-crawled-data"
---

# Field-Level Freshness Contracts for Crawled Data

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-11-14T11:50:28.975Z  
> **Full Technical Research:** [Field-Level Freshness Contracts for Crawled Data](https://botslave.com/blog/field-level-freshness-contracts-crawled-data)

## Summary

Daily crawl is not a data contract. How HTTP freshness, Age and lastmod semantics differ per field, and how to specify and measure per-field freshness.

## Operational Checklist & Key Takeaways

- `price`, budget 900 seconds, basis `explicit_expiry`
- `stock_status`, budget 300 seconds, basis `change_detection`
- `description`, budget 604800 seconds, basis `page_lastmod`
- **Heuristic freshness is cheap but weak evidence.** When no explicit expiry exists, a cache may estimate a lifetime. Treat that estimate as a hypothesis about the source's change rate, not as a promise.
- **Revalidation costs requests.** Conditional requests reduce transfer but still consume a round trip; full refetches cost more and give stronger evidence. The right choice is per field.
- **`stale-while-revalidate` deliberately serves stale data.** During its bounded window the response is stale by definition. If the consumer cannot tolerate that, the field needs a different basis.

## Architecture & Playbook Outline

- A daily crawl answers a scheduling question
- Five timestamps your feed is probably conflating
- What HTTP caching does and does not tell you
- A field-level freshness contract you can paste into an SOW
- Worked example: three fields, three budgets (illustrative)
- A five-question diagnostic before you accept a feed
- Failure handling and the tradeoffs you are choosing
- Acceptance checks for the first delivery
- What to send before you commit
- Sources

## Reference Snippets & Decision Tables

| Timestamp | Question it answers | Typical failure when missing |
|---|---|---|
| `source_event_at` | When did the source last change this field? | Unknown; treated as equal to crawl time |
| `origin_validated_at` | When did the origin last generate or validate the response? | A response reused from a cache looks newly fetched |
| `observed_at` | When did the collector receive this representation? | The only timestamp many feeds carry |
| `validated_at` | When did the supplier last confirm the value against a fresh origin response? | Change detection is assumed, not evidenced |
| `delivered_at` | When did the buyer's system receive the row? | Latency between run and use is invisible |

```json
{
  "field": "price",
  "source_url": "https://example.com/product/123",
  "required": true,
  "freshness_budget_seconds": 3600,
  "freshness_basis": "explicit_expiry",
  "revalidation_method": "conditional_request",
  "observed_at_utc": "2026-11-14T09:00:00Z",
  "origin_age_seconds_at_observation": 1200,
  "value_hash": "sha256:...",
  "validated_at_utc": "2026-11-14T09:00:04Z",
  "stale_action": "hold_and_flag",
  "owner": "pricing_ops"
}
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Field-Level Freshness Contracts for Crawled Data](https://botslave.com/blog/field-level-freshness-contracts-crawled-data).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
