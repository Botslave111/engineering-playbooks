---
title: "The Watermark Gap: Records That Fall Between Two Runs"
description: "A daily sync can report success and still miss rows. Define a half-open run window, overlap the bound, and prove which records fell between two runs."
canonical_url: "https://botslave.com/blog/daily-sync-watermark-gap"
---

# The Watermark Gap: Records That Fall Between Two Runs

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-12-03T06:29:49.272Z  
> **Full Technical Research:** [The Watermark Gap: Records That Fall Between Two Runs](https://botslave.com/blog/daily-sync-watermark-gap)

## Summary

A daily sync can report success and still miss rows. Define a half-open run window, overlap the bound, and prove which records fell between two runs.

## Operational Checklist & Key Takeaways

- the source, the candidate key, and whether a record can appear as more than one row;
- the incremental field, what it means, and the answers to the five questions above;
- the lower bound, as a declared instant with a stated timezone, and whether it is inclusive;
- the upper bound, on the same terms, and which clock produced it;
- the tie-break key, or the rule for re-reading a value-equal set;
- the lookback length, if one is used, and the class of late write it is meant to catch;

## Architecture & Playbook Outline

- Three objects that are usually called "the sync"
- A green run answers a different question than the one being asked
- A half-open window, tied at both ends
- The row no filter returns
- Daylight saving moves the fire time, not the window
- Inputs, outputs and units
- Original asset: the window contract and the coverage ledger
- Worked example: one short day, three causes
- Failure handling and the tradeoffs behind it
- Acceptance checks before you sign a delivery window
- Where this sits next to the rest of the work
- What this page does not settle
- A feasibility conversation
- Related research

## Reference Snippets & Decision Tables

| Field | What it records |
| --- | --- |
| window_id | a stable identifier for this declaration |
| target_object | the destination table, file or endpoint the window feeds |
| lower_bound | the declared start instant, with offset or timezone name |
| lower_inclusive | yes or no, stated rather than assumed |
| upper_bound | the declared end instant, on the same terms |
| bound_clock | which clock produced each bound, and where it is recorded |
| incremental_field | the field the window filters on, and its meaning in the source |
| field_nullable | whether the field can be NULL, and the rule when it is |
| tie_break_key | the secondary ordering key, or the re-read rule for a value-equal set |
| lookback | the overlap length, and the class of late write it is meant to catch |
| schedule_basis | the schedule expression, and whether it is anchored to UTC or to a local calendar |
| dst_rule | what happens to the band on a day that is not 24 hours long |
| delete_rule | how a disappearance is represented, or the recorded decision that it is not |
| denominator_source | the query or report that supplies a count independent of the pipeline |
| acceptance_identity | the arithmetic that must close, written out in full |
| owner_role | the role, not the person, that answers for this window |

| Column | What it records |
| --- | --- |
| run_id, window_id, attempt | which execution, which declaration, which try |
| lower_bound, upper_bound | the bounds as the run applied them, not as declared |
| denominator_count | the independent count for the same predicate, and when it was taken |
| rows_returned | what the query actually gave back |
| distinct_records | the count after resolving duplicates on the key |
| loaded_new, loaded_updated, unchanged | the outcome split, per record |
| out_of_window | records returned that fall outside the declared bounds |
| held_null_field | records the filter cannot describe, kept visible rather than dropped |
| rejected | records refused, each with a reason code and an owner role |
| never_examined | denominator minus everything above, stated explicitly |
| prior_upper_bound | the previous run's declared upper bound, for the seam check |
| seam_state | closed, overlapping or gapped, with the band written out |
| owner_role, closed_at | who answers for the row, and when it stopped moving |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| A cron cadence mistaken for a coverage claim | the interval has no width, and the run still succeeds | declare the window as two instants, separate from the trigger | the window must be written before the first run, which delays delivery by design |
| An exclusive lower bound on a declared-inclusive window | records sitting exactly on the seam are absent, every time | fix inclusive or exclusive in the declaration, and compare bounds as applied | a wider rule re-reads a value-equal set on every run |
| A bound taken from the clock at assembly | the run's own bounds drift by minutes between runs | store the declared bounds, and compare as-applied against as-declared | two extra fields to maintain per run |
| Records the incremental field cannot describe | the run is correct and the class is missing | hold them in a named state with a count, or add a second predicate with its own closure | a second predicate is a second contract to keep current |
| A resync that repeats the same predicate | the same rows are missing after the repair | treat the resync as a new window declaration, not as a retry | the repair is slower and must be scoped |
| A local-calendar schedule across a DST change | one hour gapped, or one hour double-covered | state the rule for the band, and record the seam state per adjacent pair | an explicit rule needs a decision about which run owns the hour |
| Deletions never represented | records that vanish upstream stay live downstream | record the decision, or add an explicit deletion signal with its own evidence | deletion by omission is a data-loss risk |
| Retry counted as coverage | the ledger's counts exceed the denominator | count records and attempts separately, and never sum them | two numbers to explain in a review |
| A denominator owned by the pipeline | the shortfall is arithmetically invisible | take the count from a source the pipeline does not write | an independent count can disagree, and the disagreement is the finding |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [The Watermark Gap: Records That Fall Between Two Runs](https://botslave.com/blog/daily-sync-watermark-gap).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
