---
title: "Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records"
description: "Monitor product data for missing fields, stale observations and silent extraction errors with a practical review and escalation workflow."
canonical_url: "https://botslave.com/blog/product-data-quality-monitoring"
---

# Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-10-29T03:01:54.298Z  
> **Full Technical Research:** [Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records](https://botslave.com/blog/product-data-quality-monitoring)

## Summary

Monitor product data for missing fields, stale observations and silent extraction errors with a practical review and escalation workflow.

## Operational Checklist & Key Takeaways

- A versioned target manifest: the products or variants expected in this run, the source for each and any agreed exclusions. If discovery is part of the job, record its rule and any independent reference list available.
- The intended record grain: for example, one observation of one variant at one time in one viewing context. A product, a variant, a snapshot, a delivered row and a network request are different units.
- A field dictionary specifying required values, price type, currency, variant identity, timezone, source context and the treatment of unknown values.
- The run identifier, collection window, schema and extractor versions, target-level outcomes and timestamps.
- A permitted evidence policy: what source material or derived evidence can be retained, who can inspect it, and when it must be deleted.
- [JSON Schema: Object reference](https://json-schema.org/understanding-json-schema/reference/object), accessed 29 October 2026: object properties and required fields.

## Architecture & Playbook Outline

- Start with a run contract, not a dashboard
- Check each run in layers
- A decision table for every run
- Worked example: a synthetic run decision
- Investigate without hiding the failure
- Acceptance checklist for ongoing monitoring
- Discuss feasibility
- References

## Reference Snippets & Decision Tables

| Signal | Evidence to retain | Decision rule to agree | Owner action |
| --- | --- | --- | --- |
| Missing targets | Manifest version and final target statuses | Hold if completeness falls below the agreed limit or a critical target is unresolved | Investigate failed and unattempted targets; record exclusions |
| Missing required fields | Field-level counts and affected target IDs | Hold or restrict delivery according to field criticality | Inspect parsing and source context; do not fill unknowns with invented values |
| Stale observations | `observed_at`, evaluation time and age | Hold affected records if age exceeds the agreed window | Check whether collection was missed or an older value was carried forward |
| Duplicate keys | Record-grain definition and duplicate IDs | Hold affected records if duplicates could change downstream results | Distinguish repeat delivery from legitimate history |
| Price or identity mismatch | Sample selection, permitted evidence and reviewer result | Hold when the agreed mismatch rule is met | Check variant, currency, promotion and viewing context |
| Unknown coverage | Discovery rule and available reference list | Label coverage unknown; apply the agreed escalation rule | Obtain a reference or limit claims about the dataset |

| Final target outcome | Count | Meaning |
| --- | ---: | --- |
| Complete | 18 | Required fields are present |
| Partial | 1 | Currency is unknown |
| Failed | 1 | Source could not be inspected within the permitted window |
| Unattempted | 0 | No target was left without an attempt |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Product Data Quality Monitoring: Detect Missing, Stale and Incorrect Records](https://botslave.com/blog/product-data-quality-monitoring).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
