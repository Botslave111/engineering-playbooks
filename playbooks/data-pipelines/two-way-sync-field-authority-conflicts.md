---
title: "Two-Way Sync Conflicts: Decide Which System Owns Each Field"
description: "Field authority for two-way syncs: name the system that originates each field, define what a partial write means, refuse the stale overwrite, and log every conflict."
canonical_url: "https://botslave.com/blog/two-way-sync-field-authority-conflicts"
---

# Two-Way Sync Conflicts: Decide Which System Owns Each Field

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-12-06T01:32:12.479Z  
> **Full Technical Research:** [Two-Way Sync Conflicts: Decide Which System Owns Each Field](https://botslave.com/blog/two-way-sync-field-authority-conflicts)

## Summary

Field authority for two-way syncs: name the system that originates each field, define what a partial write means, refuse the stale overwrite, and log every conflict.

## Operational Checklist & Key Takeaways

- Which system **originates** the value, meaning the only writer whose value stands when the two sides disagree.
- Which actors or systems **may overwrite** it once it exists, and under what condition.
- What the sync does with a write that was built from a value that has since changed.
- the systems involved, and which one holds the record of record for the object;
- the record key, and whether it is stable and identical on both sides;
- every field in scope, with its originating system, its permitted overwriters and its null rule;

## Architecture & Playbook Outline

- The decision that gets skipped before a build is quoted
- A write is a claim about a record, not a single value
- Refusing a stale write has documented mechanisms
- Inputs, outputs and units
- Original asset: field-authority matrix, write-policy sheet and conflict ledger
- Worked example: one price, two writers, seven attempts
- Failure handling and the tradeoffs behind it
- Acceptance checks before you build a two-way sync
- Where this sits next to the rest of the work
- What makes this a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Field | Originates in | May overwrite | Null rule | Stale-write action | Conflict owner |
| --- | --- | --- | --- | --- | --- |
| retail_price | storefront (merchandiser) | storefront only for 48h after a manual edit | omitted means unchanged | refuse and notify pricing role | pricing owner |
| cost_price | ERP | ERP | never null; reject the record | refuse and hold | finance owner |
| stock_status | storefront operations | storefront | null means unknown, not zero | refuse, then re-read | operations owner |
| title_copy | PIM | PIM | omitted means unchanged | accept, log a superseded edit | content owner |
| margin_pct | derived, neither side | nobody writes it | recompute, never send | reject the inbound field | data owner |

| Column | What it records |
| --- | --- |
| destination, endpoint, method | which system, which call, which verb |
| documented body semantics | whole-set, merge or replace, quoted from that destination's docs |
| partial-write meaning | what an omitted member does, and what a null does |
| staleness mechanism | the version field, validator or condition available, or "none documented" |
| refusal signal | the status code or error the caller will actually see |
| read-back query | the request that shows the stored value afterwards |
| prior-value retention | whether the previous value is recoverable, and for how long |
| evidence date | the date the documentation above was read |

| Column | What it records |
| --- | --- |
| conflict_id, record_key, field | which conflict, which record, which field |
| incoming_value, incoming_source | what arrived, and from which writer |
| stored_value, stored_source | what was there, and which writer put it there |
| detected_at, detection_method | the instant, and whether it was a refusal or a read-back comparison |
| resolution | accepted incoming, accepted stored, held, or refused |
| decided_by_role, decided_at | the role under the matrix, and when |
| write_applied, read_back_result | whether a write landed, and what the destination shows now |
| reopened | whether a later edit reopened the same question |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Two-Way Sync Conflicts: Decide Which System Owns Each Field](https://botslave.com/blog/two-way-sync-field-authority-conflicts).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
