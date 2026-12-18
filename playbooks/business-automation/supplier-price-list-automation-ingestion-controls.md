---
title: "Supplier Price List Automation: Validate Before the Catalog Update"
description: "A buyer's contract for automating supplier price-list ingestion: per-supplier mapping, identifier checks, change thresholds, approval gates and run evidence."
canonical_url: "https://botslave.com/blog/supplier-price-list-automation-ingestion-controls"
---

# Supplier Price List Automation: Validate Before the Catalog Update

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-20T07:10:37.887Z  
> **Full Technical Research:** [Supplier Price List Automation: Validate Before the Catalog Update](https://botslave.com/blog/supplier-price-list-automation-ingestion-controls)

## Summary

A buyer's contract for automating supplier price-list ingestion: per-supplier mapping, identifier checks, change thresholds, approval gates and run evidence.

## Operational Checklist & Key Takeaways

- the supplier, file hash, received time and mapping version;
- the counts from the worked example, with every row accounted for;
- the proposed changes, with before and after values, grouped by change class;
- every held row with its reason, and every unmatched or ambiguous row;
- the effective date and the target system for the write;
- the named approver, the decision and the time of the decision.

## Architecture & Playbook Outline

- The demand signal is a recurring file, not a one-off import
- Intake: describe each supplier file before anyone writes a parser
- Map columns per supplier, and version the mapping
- Match every row to exactly one internal object
- Classify the change before you set a threshold
- Worked example: 4,812 rows is not 4,812 price changes
- Keep a person on the writes that carry commercial risk
- Acceptance checks before you pay for supplier price-list automation
- Where it breaks, and the tradeoffs worth naming
- A first pilot that answers a buying question
- Sources
- Related research

## Reference Snippets & Decision Tables

| Intake field | What it records | Why it changes the build |
|---|---|---|
| Supplier and contact | Who sends the file and who answers a layout question | Defines the escalation owner when a file is wrong |
| Delivery channel | Email attachment, download link, portal export, API | Determines how the run is triggered and what can be re-fetched |
| File format | Extension, delimiter, encoding, number of sheets or tables | Sets the parser and the failure checks |
| Cadence and arrival window | Weekly, monthly, quarterly; expected day and time | Defines lateness and "missing file" handling |
| Layout version | Header row position, column order, notes and totals rows | Makes drift detectable instead of silent |
| Identifier columns | Supplier SKU, buyer SKU, GS1 key, description only | Decides whether a row can be matched at all |
| Price semantics | Cost or selling price, per unit or per case, tax basis | Prevents a correct number in the wrong column |
| Currency and unit of measure | Currency of the file; pack size and unit | Stops arithmetic on incompatible values |
| Effective date | Whether the file states when prices apply | Separates "received" from "in force" |
| Sample retention | Last two consecutive files, redacted | Gives the pilot a test set and a baseline |

| Supplier column | Canonical field | Required | Transform | Validation |
|---|---|---|---|---|
| `ART_NO` | `supplier_sku` | yes | Trim, preserve case | Non-empty; no duplicate with a different price |
| `EAN` | `gs1_key` | no | Digits only | Length and check digit |
| `DESCRIPTION` | `description` | yes | Trim, collapse whitespace | Non-empty; never used as the only match key |
| `PACK` | `pack_size` | yes | Parse number and unit | Positive number; unit from a closed list |
| `COST` | `unit_cost` | yes | Decimal, stated currency | Numeric; non-negative; currency present |
| `CURR` | `currency` | yes | Upper case | From a closed list; mismatch with supplier profile is an exception |
| `VALID_FROM` | `effective_date` | no | Calendar date | Valid date; future dates flagged |
| anything else | `unmapped` | no | None | Quarantined, visible in the run report |

| Change class | Example | Default route |
|---|---|---|
| Unchanged | Same cost, same pack, same currency | No write; counted in the report |
| Cost change within tolerance | Small movement in buying cost | Apply or propose, per agreed policy |
| Cost change beyond tolerance | Large movement, or a move in the wrong direction | Hold for named approver |
| Selling price change | A change to the price customers see | Separate approval; never inferred from cost alone |
| Pack size or unit change | Case quantity or unit of measure changes | Hold; cost per unit must be recomputed and checked |
| Currency change | File switches currency or omits it | Hold; no arithmetic until resolved |
| Future effective date | File states a later start date | Store, do not apply early |
| New item | Identifier not in the catalog | Create or link only by an approved rule |
| Missing from file | Previously listed item absent | Review; absence is not proof of discontinuation |
| Duplicate conflict | Two rows, same item, different prices | Hold both; do not pick one |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Supplier Price List Automation: Validate Before the Catalog Update](https://botslave.com/blog/supplier-price-list-automation-ingestion-controls).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
