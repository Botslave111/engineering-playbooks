---
title: "Product Data Extraction Accuracy: Field-Level Test Plan"
description: "Measure product data extraction accuracy on frozen HTML snapshots: score per-field F1, support, null-vs-absent misses, and DOM errors before paying."
canonical_url: "https://botslave.com/blog/product-data-extraction-accuracy-test"
---

# Product Data Extraction Accuracy: Field-Level Test Plan

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-12-15T11:25:21.767Z  
> **Full Technical Research:** [Product Data Extraction Accuracy: Field-Level Test Plan](https://botslave.com/blog/product-data-extraction-accuracy-test)

## Summary

Measure product data extraction accuracy on frozen HTML snapshots: score per-field F1, support, null-vs-absent misses, and DOM errors before paying.

## Operational Checklist & Key Takeaways

- **Live URLs invalidate side-by-side tests:** E-commerce pages can display different prices and availability by visitor location and time of day, so fair comparisons replay identical WARC snapshots or serialized response fixtures across every candidate system.
- **Separate broken page inputs from parser logic:** Pre-extraction input validation isolates temporary retrieval retries, unsupported page templates, and non-product URLs before field-level precision, recall, and F1 are calculated.
- **Genuine source absences must never inflate accuracy:** Under strict matching rules, predicting `None` when ground truth is empty scores zero true positives, and in JSON `null` is not equivalent to an absent key.
- Sample sizing and catalog stratification belong to the [crawl pilot sampling plan](https://botslave.com/blog/crawl-pilot-sampling-plan), not here.
- Recurring run governance—manifest reconciliation, freshness clocks, drift alerts, and pass/hold/partial-delivery decisions—belongs to [product data quality monitoring](https://botslave.com/blog/product-data-quality-monitoring), not here.
- Use **frozen WARC replay** when comparing external black-box extraction systems that require full sub-resource rendering, while logging any page that fails snapshot replay as an excluded capture hazard rather than a parser win or loss.

## Architecture & Playbook Outline

- Key Takeaways
- Why Headline Extraction Accuracy Percentages Hide Production Defects
- Freezing Identical Inputs and Separating Input Validation from Parsing
- Field-Level Scoring Rules: Hard Matching, Null-vs-Absent Semantics, and Uncertainty
- Technical Inputs, Outputs, Counting Units, and Evaluation Contract Schema
- Illustrative Example (Synthetic): 50-Snapshot Evaluation Scorecard and Failure Taxonomy
- Failure Handling, Tradeoffs, Access Boundaries, and Verifiable Acceptance Criteria
- Frequently Asked Questions
- Scope a Product Data Extraction Pilot
- Sources
- Related research

## Reference Snippets & Decision Tables

| Ground Truth (`true`) | Prediction (`pred`) | Match Condition | `TP` | `FP` | `FN` | Buyer Interpretation |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| Empty (absent on page) | `None` | True absence | 0 | 0 | 0 | Correctly abstained; **must not** inflate precision or recall |
| Non-empty | `None` | Missed extraction | 0 | 0 | +1 | Recall loss (missing required value) |
| Empty (absent on page) | Non-null | Hallucinated value | 0 | +1 | 0 | Precision loss (e.g., related-product price bleed) |
| Non-empty | Non-null | `pred in true` | +1 | 0 | 0 | Verified exact extraction |
| Non-empty | Non-null | `pred not in true` | 0 | +1 | +1 | Wrong value penalized in **both** precision and recall |

```json
{
  "snapshot_id": "snap_m04_0017",
  "merchant_template_id": "merchant_04",
  "split": "unseen_merchant_test",
  "capture_format": "serialized_http_fixture",
  "input_validation": {
    "outcome": "valid",
    "reason": null
  },
  "fields": {
    "price": {
      "match_rule": "decimal_no_currency",
      "ground_truth": ["49.90"],
      "prediction_state": "present",
      "prediction_value": "59.90",
      "counts": { "tp": 0, "fp": 1, "fn": 1 },
      "defect_code": "MARKUP_REGULAR_VS_VISIBLE_DISCOUNT"
    },
    "availability": {
      "match_rule": "enum_strict_no_backfill",
      "ground_truth": ["OutOfStock"],
      "prediction_state": "present",
      "prediction_value": "InStock",
      "counts": { "tp": 0, "fp": 1, "fn": 1 },
      "defect_code": "MISSED_OUT_OF_STOCK"
    },
    "sku": {
      "match_rule": "strict_id_no_prefix_or_truncation",
      "ground_truth": [],
      "prediction_state": "null_explicit",
      "prediction_value": null,
      "counts": { "tp": 0, "fp": 0, "fn": 0 },
      "defect_code": null
    }
  }
}
```

| Field & Rule | Support | True Absence (`0/0/0`) | Exact `TP` | Wrong Non-Null (`+FP, +FN`) | Missed `None` (`+FN`) | Hallucinated on Empty (`+FP`) | Total `FP` / `FN` | Precision | Recall | F1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `price` (`Decimal`, no currency) | 40 | 3 | 34 | 4 | 2 | 1 | 5 / 6 | 87.2% | 85.0% | 86.1% |
| `availability` (all states combined) | 44 | 0 | 39 | 5 | 0 | 0 | 5 / 5 | 88.6% | 88.6% | 88.6% |
| `availability` (`OutOfStock` class only) | 6 | 0 | 2 | 0* | 4 | 1* | 1 / 4 | 66.7% | 33.3% | 44.4% |
| `sku` (strict ID, no prefix/truncation) | 32 | 10 | 24 | 5 | 3 | 2 | 7 / 8 | 77.4% | 75.0% | 76.2% |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Product Data Extraction Accuracy: Field-Level Test Plan](https://botslave.com/blog/product-data-extraction-accuracy-test).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
