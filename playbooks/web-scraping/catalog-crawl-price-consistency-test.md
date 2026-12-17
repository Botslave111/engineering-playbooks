---
title: "Same URL, Different Price: What Your Catalog Crawl Must Prove"
description: "Same URL, different price on every pass? Separate personalization, experiments, session and geo state from real price changes before you accept a catalog feed."
canonical_url: "https://botslave.com/blog/catalog-crawl-price-consistency-test"
---

# Same URL, Different Price: What Your Catalog Crawl Must Prove

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-14T06:53:32.215Z  
> **Full Technical Research:** [Same URL, Different Price: What Your Catalog Crawl Must Prove](https://botslave.com/blog/catalog-crawl-price-consistency-test)

## Summary

Same URL, different price on every pass? Separate personalization, experiments, session and geo state from real price changes before you accept a catalog feed.

## Operational Checklist & Key Takeaways

- Product or variant key, recorded independently of the displayed title.
- Exact URL requested, including the path and any query string that belongs to the product identity.
- Requested market and requested currency, recorded as requested rather than inferred from the response.
- Session state: anonymous, logged-in, or another documented state, captured only where the buyer has a permitted basis to use it.
- Collection path and the request context the collector actually controls, recorded rather than guessed.
- Extraction rule and its version, including which page element or structured-data field supplies the price.

## Architecture & Playbook Outline

- The disagreement can exist before any price changes
- Six explanations to separate
- Inputs, outputs and assumptions
- The three-pass consistency protocol
- The observation ledger
- The disagreement decision table
- Worked example: one synthetic page, three passes
- Failure modes and tradeoffs
- Acceptance checks before you approve a price feed
- What to send for a feasibility discussion
- Sources

## Reference Snippets & Decision Tables

| Explanation | What it can look like | What it does not prove |
| --- | --- | --- |
| Different offer or variant | Price and availability differ while the URL is unchanged; a pack size, seller, colour or selected option differs | A price change at the source |
| Extraction or processing error | The raw page contains several numbers and the parser selects or transforms the wrong one | That the source changed anything |
| Session, personalization or market context | A response changes with cookie, login, saved preference or requested market | That the source runs a price experiment |
| Cache variance | A stored representation is reused under request fields that do not match the original request | Intent, or a permanent price |
| Real change | The source actually changed price or availability between observations | That the change is stable, or that an A/B test caused it |
| Not a price observation | A challenge, throttle or error response appears instead of a normal product representation | That a price changed; route the response to classification |

| Pass | What stays fixed | What changes | What it tests | What it cannot prove |
| --- | --- | --- | --- | --- |
| A: baseline | Product key, URL, requested market and currency, session state, collection path, extraction rule | Nothing; this is the first observation | The declared production context | Anything about stability |
| B: immediate repeat | Everything in pass A | A new request with the same declared context | Run-to-run repeatability | Which input caused a difference |
| C: one-input probe | Everything in pass A except one documented input | Exactly one of session state, requested market, or collection path | Whether that one input is associated with a different representation | Intent, permission or a permanent price |

| Field | Why it is needed | Evidence status |
| --- | --- | --- |
| `pass_id` | Separates observations from re-parses and reruns | Captured by the collector |
| `timestamp` | Distinguishes an immediate repeat from a later observation | Captured by the collector |
| `product_key` | Holds identity constant | Declared by the buyer or derived from the URL |
| `url` | Proves the same resource was requested | Captured by the collector |
| `requested_market` | Separates market context from product change | Declared by the buyer |
| `requested_currency` | Prevents a currency comparison from being read as a price change | Declared by the buyer |
| `session_state` | Records anonymous, logged-in or other permitted state | Declared by the buyer; not inferred |
| `collection_path` | Separates fetch and rendered paths | Declared by the collector |
| `extraction_rule_version` | Makes the parsed value reproducible | Declared by the buyer |
| `response_status` | Removes blocks and errors from price comparison | Captured by the collector |
| `representation_signals` | Records `Vary` or cache signals where present | Captured if exposed; absence is an observation, not proof |
| `raw_price_text` | Preserves the source string before parsing | Captured from the stored response |
| `parsed_price` | Records the output that the feed would deliver | Produced by the extraction rule |
| `agreement_result` | States agree, disagree or not comparable | Computed across passes |
| `classification` | Links the row to the decision table | Assigned by the reviewer |
| `next_test` | Prevents an unresolved disagreement from becoming a silent assumption | Assigned by the reviewer |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Same URL, Different Price: What Your Catalog Crawl Must Prove](https://botslave.com/blog/catalog-crawl-price-consistency-test).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
