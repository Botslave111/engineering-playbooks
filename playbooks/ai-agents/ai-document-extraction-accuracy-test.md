---
title: "AI Document Extraction Accuracy: A Buyer's Acceptance Test"
description: "A buyer's acceptance test for AI document extraction: labeled samples, per-field precision/recall/F1, confidence thresholds, match rules and human-review load."
canonical_url: "https://botslave.com/blog/ai-document-extraction-accuracy-test"
---

# AI Document Extraction Accuracy: A Buyer's Acceptance Test

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-11-17T07:17:52.047Z  
> **Full Technical Research:** [AI Document Extraction Accuracy: A Buyer's Acceptance Test](https://botslave.com/blog/ai-document-extraction-accuracy-test)

## Summary

A buyer's acceptance test for AI document extraction: labeled samples, per-field precision/recall/F1, confidence thresholds, match rules and human-review load.

## Operational Checklist & Key Takeaways

- **Auto-accept** only fields whose measured performance at the chosen threshold clears your tolerance, and only for documents inside the sampled scope.
- **Human review** for values below threshold, unextractable fields, ambiguous documents and any document type outside the labeled sample.
- **Reject or hold** when required fields are missing, when two source documents contradict each other, or when authorization for the source has expired.
- **Blocked request or quota.** A vendor API or source rejects calls. Expected: bounded retries with backoff, a visible failure state, and no partial record presented as complete. Distinguish document unreadable from service refused.
- **Budget or queue exhaustion.** The run hits the agreed page or call ceiling. Expected: a clean stop with counts of processed and deferred documents, not a silent truncation.
- **Contradictory sources.** A purchase order and its invoice disagree on quantity or total. Expected: one record carrying both values, both locations and a conflict flag, with no automatic overwrite.

## Architecture & Playbook Outline

- The decision the acceptance test must support
- Freeze the field schema and the match rules before you sample
- Build a labeled sample that looks like your worst week
- Measure per field, and keep the raw counts
- Turn confidence into a reviewer-load budget
- Force the failure cases before sign-off
- Acceptance checks to sign
- Retest, drift and what this test cannot prove
- A feasibility conversation, with samples
- Sources
- Related research

## Reference Snippets & Decision Tables

| Element | What to specify |
|---|---|
| Input | Document types, source systems, page limits, languages, expected quality bands |
| Field schema | Field names, types, units, allowed values, required versus optional |
| Match rules | Normalization, tolerance, what counts as a match |
| Output | One record per document with value, confidence, source location, schema version |
| Decision | Auto-accepted, reviewed or rejected, with a reason code |
| Evidence | Processor or model version, threshold, rules version, reviewer, timestamp |

| Field | Type | Normalization | Match rule | Required | Critical |
|---|---|---|---|---|---|
| invoice_number | string | trim, upper case | exact after normalization | yes | yes |
| invoice_date | date | ISO 8601 calendar date | exact date | yes | yes |
| supplier_tax_id | string | strip spaces and punctuation | exact | yes | yes |
| line_item_total | money | decimal, two places, same currency | exact to the cent | yes | yes |
| currency | enum | ISO 4217 code | exact | yes | no |

| Field | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| invoice_number | 57 | 1 | 3 | 98.3% | 95.0% | 96.6% |
| invoice_date | 54 | 2 | 6 | 96.4% | 90.0% | 93.1% |
| supplier_tax_id | 48 | 0 | 12 | 100.0% | 80.0% | 88.9% |
| line_item_total | 51 | 4 | 9 | 92.7% | 85.0% | 88.7% |
| currency | 59 | 0 | 1 | 100.0% | 98.3% | 99.2% |
| **Micro average** | **269** | **7** | **31** | **97.5%** | **89.7%** | **93.4%** |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [AI Document Extraction Accuracy: A Buyer's Acceptance Test](https://botslave.com/blog/ai-document-extraction-accuracy-test).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
