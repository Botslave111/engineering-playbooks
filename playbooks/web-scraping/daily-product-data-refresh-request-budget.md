---
title: "Daily Product Data Refresh: What the Request Budget Actually Covers"
description: "Turn a 'daily refresh' quote into a request budget: reconcile products, variants, URLs and requests, then test rate limits, retries and the observation window."
canonical_url: "https://botslave.com/blog/daily-product-data-refresh-request-budget"
---

# Daily Product Data Refresh: What the Request Budget Actually Covers

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-13T02:33:09.858Z  
> **Full Technical Research:** [Daily Product Data Refresh: What the Request Budget Actually Covers](https://botslave.com/blog/daily-product-data-refresh-request-budget)

## Summary

Turn a 'daily refresh' quote into a request budget: reconcile products, variants, URLs and requests, then test rate limits, retries and the observation window.

## Operational Checklist & Key Takeaways

- 120,000 variants to observe, counted as the unit.
- Three requests per variant per pass, itemised as listing, detail and offer.
- An eight-hour observation window, or 28,800 seconds.
- 20 requests per second, with its scope and basis left undefined on purpose, because that is how such figures usually arrive.
- A 30% retry provision, assumed rather than observed.
- **Extend the window.** 624,000 requests at 20 per second need 31,200 seconds, which is 8 hours 40 minutes, 40 minutes longer. If "daily" really means "every 24 hours", this is usually the cheapest and most honest fix, and it costs nothing but wording.

## Architecture & Playbook Outline

- A freshness promise is a request budget in disguise
- Requests per record is a property of the template, not the catalog
- Rate, scope and basis: three fields, not one
- The retry provision is an estimate, not a setting
- The Refresh Budget Record (original asset)
- Worked example (synthetic): 120,000 variants in an eight-hour window
- What the budget does not prove
- Questions to settle before you sign
- Scope a request budget on your sample
- Sources

## Reference Snippets & Decision Tables

| Field | What to record | Why the budget fails without it |
| --- | --- | --- |
| `unit_name` and `unit_count` | Whether the promise counts products, variants, URLs or delivered rows, and the number | Four different quantities; the quote often names one and means another |
| `unit_basis` | Where the count came from, and when | A count from a sitemap and a count from a prior delivery are different evidence |
| `requests_per_record` | Requests per record per pass, itemised by purpose: listing, detail, offer | This is the exchange rate between the unit sold and the unit spent |
| `requests_per_record_basis` | Measured on a sample, or assumed from a template | A template assumption is a hypothesis until a pilot measures it |
| `passes` and `recheck_fraction` | Number of passes, and the share of records rechecked inside the same window | Each pass and each recheck costs its own slots |
| `rate_value`, `rate_scope`, `rate_basis` | Requests per second, what the limit applies to, and whether the figure is documented, observed or assumed, with a date | An unscoped rate is not a budget input |
| `window_start`, `window_end`, `timezone`, `clock_basis` | The observation window and the clock it is measured against | An eight-hour window in two timezones is two different promises |
| `pause_allowance` | Time reserved for waits the source may request | Honouring a wait spends the same window |
| `retry_provision` and `provision_basis` | Expected share of resends, labelled observed, documented or assumed | The multiplier that turns a plan into a requirement |
| `parsing_and_delivery_allowance` | Effort outside the network phase | A budget that ends at the last request still has to produce a file |

| Decision | Use when | Evidence the buyer should receive |
| --- | --- | --- |
| Covered | Required requests fit inside available slots with a stated margin, and every input with a material effect is observed or explicitly assumed | The four numbers, the basis for each input, and the margin |
| Partial, named | The budget closes only for a stated subset: a fraction of records, a reduced recheck, or an extended window | Which records sit outside the budget, and why |
| Not covered | Required requests exceed available slots under every combination the quote allows | The arithmetic, and which input would have to change |

| Scenario | Requests required | Slots available | Coverage | Decision |
| --- | --- | --- | --- | --- |
| One pass | 468,000 | 576,000 | 81.3% of the window | Covered, 108,000 slots spare |
| One pass plus a recheck of every variant | 468,000 + 156,000 = 624,000 | 576,000 | 92.3% | Not covered; short by 48,000 requests |
| One pass plus two rechecks of every variant | 468,000 + 312,000 = 780,000 | 576,000 | 73.8% | Not covered; short by 204,000 requests |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Daily Product Data Refresh: What the Request Budget Actually Covers](https://botslave.com/blog/daily-product-data-refresh-request-budget).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
