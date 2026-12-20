---
title: "Deleted Upstream, Still Live Downstream: Proving a Product Was Retired"
description: "A product removed upstream can stay live in your catalogue for months. Grade the deletion evidence, run a full-set pass, and prove every vanished SKU got a decision."
canonical_url: "https://botslave.com/blog/deleted-upstream-still-live-downstream"
---

# Deleted Upstream, Still Live Downstream: Proving a Product Was Retired

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-12-09T11:16:20.246Z  
> **Full Technical Research:** [Deleted Upstream, Still Live Downstream: Proving a Product Was Retired](https://botslave.com/blog/deleted-upstream-still-live-downstream)

## Summary

A product removed upstream can stay live in your catalogue for months. Grade the deletion evidence, run a full-set pass, and prove every vanished SKU got a decision.

## Operational Checklist & Key Takeaways

- the source endpoints in scope, and which one is authoritative for existence as opposed to price, stock or content;
- the key, its normalisation rule, and evidence that the same product carries the same key on both sides;
- whether an explicit deletion signal exists, and its documented retention window if it does;
- every lifecycle state the source exposes, quoted from its own documentation, and which of those states mean not sold for your business;
- how a complete enumeration is recognised: page walk, filter, terminating condition, or a recorded decision that no complete enumeration is available;
- the status behaviour of a by-key request per endpoint, and what a 404 means there;

## Architecture & Playbook Outline

- The retirement decision is four questions, not one
- What a disappearance can actually tell you
- The evidence ladder: five grades, and what each one proves
- Inputs, outputs and units before you write a deletion rule
- Original asset: the disappearance register, the decision ledger and their identities
- Worked example: ninety vanished keys and the twenty-one that stayed live
- Failure handling and the tradeoffs behind it
- Acceptance checks before you accept a deletion rule
- Where this sits next to the rest of the work
- What this page does not settle
- What makes this a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Grade | Evidence | What it proves | What it does not prove |
| --- | --- | --- | --- |
| A | An explicit deletion signal, read inside its documented retention window | the source emitted a delete for this key at a time you can name | that your consumer saw it, or that the key will not return |
| B | A terminal lifecycle state on a record you fetched | at the time of the read, the source classified the record as not sold | that the record is absent from the source, or that the state is exposed on your endpoint |
| C | A 410 on a by-key request | the origin asserted the resource gone and likely permanent, at that instant | permanence, or that a later read will agree |
| D | A 404 with permanence unknown, or absence from one enumeration pass | that you looked once and did not find it | that the key is gone, or that the pass was complete |
| F | Nothing; the key was never re-queried | nothing at all | anything |

| Column | What it records |
| --- | --- |
| key, source_endpoint | the identifier, and which endpoint was asked |
| last_present_at, first_absent_at | the last instant the key was seen, and the first it was not |
| detection_method | enumeration pass, by-key request, deletion signal or lifecycle state |
| evidence_grade | A, B, C, D or F, with the reason |
| evidence_ref | the signal, status, state or pass that produced the grade |
| window_status | whether the evidence was read inside its own retention window |
| decision | retired, retained non-live, held, never examined or reinstated |
| decided_by_role, decided_at | the role under the rule, and when |
| reinstated_at, reinstatement_ref | if it came back, when, and on what evidence |
| owner_role | the role that answers for the row after handover |

| Column | What it records |
| --- | --- |
| pass_id, cut_off | which enumeration, and the instant it is current to |
| keys_in_scope | the delivered live set the pass covers |
| keys_present | keys the source returned |
| keys_absent | keys_in_scope minus keys_present |
| grade_counts | A, B, C, D and F, which must sum to keys_absent |
| decision_counts | retired, retained, held, never examined, which must also sum to keys_absent |
| live_after | live keys downstream after the pass |
| residual | live_after minus keys_present, with the undecided keys named |
| owner_role, closed_at | who answers for the pass, and when it stopped moving |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Deleted Upstream, Still Live Downstream: Proving a Product Was Retired](https://botslave.com/blog/deleted-upstream-still-live-downstream).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
