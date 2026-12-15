---
title: "Incremental Product Data Collection: Detect Changes Without Losing Freshness"
description: "Use a practical decision table to distinguish product-field changes, validated prior data and unknown outcomes in recurring collection."
canonical_url: "https://botslave.com/blog/incremental-product-data-change-detection"
---

# Incremental Product Data Collection: Detect Changes Without Losing Freshness

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-10-30T01:24:11.524Z  
> **Full Technical Research:** [Incremental Product Data Collection: Detect Changes Without Losing Freshness](https://botslave.com/blog/incremental-product-data-change-detection)

## Summary

Use a practical decision table to distinguish product-field changes, validated prior data and unknown outcomes in recurring collection.

## Operational Checklist & Key Takeaways

- The source, target and variant key, plus context affecting the result, such as locale, seller, selected option or other agreed request characteristics. Do not mix observations from different contexts merely because their URLs look similar.
- The last accepted record, the original field observation time and an evidence reference. Where permitted and useful, retain the representation needed to reproduce extraction; otherwise record that it is unavailable.
- Any validator received for the specific representation and context, together with its associated stored evidence. Preserve an entity tag as received, including quotes and any weak prefix.
- Extractor, normalization and field-comparison policy versions. Record which fields depend on each representation and whether a field is observed, absent, unknown or explicitly removed under the policy.
- The latest attempt time and outcome, plus a separate validation time where applicable. An attempt, an HTTP validation and a new field observation are different events.
- [RFC 9110, section 13.1.2: If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2), research extract fetched 30 October 2026: conditional request and weak entity-tag comparison semantics.

## Architecture & Playbook Outline

- Three layers of change
- Keep enough state to make a defensible comparison
- Conditional requests: useful evidence with limits
- Reusable asset: staged incremental-state decision table
- Synthetic fixtures: overlapping changes
- Worked example: a supported change and an unknown outcome
- Interpretation changes, retention and delivery
- Acceptance checks before adoption
- Discuss feasibility
- References

## Reference Snippets & Decision Tables

| Stage | Decision and handling |
| --- | --- |
| 1. Match identity and context | Verify that prior and current evidence refer to the agreed target, variant and viewing context. Without comparable prior state, establish a new baseline from authorized evidence if possible; do not emit a change against an unrelated record. Ambiguous identity makes affected fields unknown. |
| 2. Identify evidence for each dependency | A usable 200 can provide current representation evidence after identity and extraction checks. A 304 refers to a matching stored representation under its validator; it does not supply a new body. A refusal, challenge or failure supplies no new product observation. Track every dependency separately. |
| 3. Apply interpretation migrations | Apply every relevant extractor and normalization change to the evidence needed on both sides. Re-extract retained permitted evidence where adequate. Seek an authorized full representation where appropriate; it can establish a current observation, but cannot recreate missing historical evidence. If either required side cannot be interpreted under the current versions, the affected comparison is unknown. |
| 4. Apply the current comparison policy | Re-evaluate both comparable sides under the same current policy, including newly required fields. Preserve the earlier policy decision and record the migration. If required historical or current evidence is unavailable, the affected comparison is unknown. Record a policy-only reinterpretation separately; do not label it a source change. |
| 5. Compare or reuse | Only after all applicable migrations, compare supported values from both sides. Emit a source-change event only for a supported difference between comparable old and current observations. For a 304, reuse prior state only where the matching validator and all field dependencies are acceptable under the agreed policy; a 304 alone is not a new field observation or a source-change event. |
| 6. Apply field and freshness rules | Distinguish absence, extraction failure and confirmed removal under the field-specific policy. Preserve original observation time and record validation time separately. A freshness rule may reject a valid reuse decision; an unknown or failed attempt does not establish deletion. |

| Attempt | Evidence and input | Decision |
| --- | --- | --- |
| `obs-1`, 09:00 UTC | Authorized 200; extracted price `24.00 USD`; evidence `rep-1`; versions as above | Establish baseline; no prior value exists, so no change event. |
| `obs-2`, 10:00 UTC | Authorized 200; same target and context; extracted price `22.00 USD`; evidence `rep-2`; same versions | Apply the staged checks to both observations, then emit a supported price change. |
| `attempt-3`, 11:00 UTC | Access refusal; no usable representation | Current state unknown. Preserve `obs-2` as the last accepted observation, not as a newly observed 11:00 price. |

```json
{
  "event_id": "item-7:obs-1:obs-2:price-v1",
  "type": "field_change",
  "target": "item-7",
  "context": "region-A / seller-1",
  "field": "displayed_price",
  "old": {"amount": "24.00", "currency": "USD"},
  "new": {"amount": "22.00", "currency": "USD"},
  "previous_observation_id": "obs-1",
  "current_observation_id": "obs-2",
  "previous_observed_at": "2026-10-30T09:00:00Z",
  "current_observed_at": "2026-10-30T10:00:00Z",
  "evidence": ["rep-1", "rep-2"],
  "extractor_version": "extract-v1",
  "normalization_version": "norm-v1",
  "comparison_policy": "price-v1"
}
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Incremental Product Data Collection: Detect Changes Without Losing Freshness](https://botslave.com/blog/incremental-product-data-change-detection).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
