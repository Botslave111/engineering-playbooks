---
title: "Backfill a Corrected Data Feed Without Double Counting"
description: "Apply a corrected supplier batch to loaded history: choose upsert, versioned append or a bounded rebuild, bound the blast radius, and prove the restatement closed."
canonical_url: "https://botslave.com/blog/corrected-feed-backfill-restatement"
---

# Backfill a Corrected Data Feed Without Double Counting

> **Category:** Automation · **Area:** `data-pipelines` · **Published:** 2026-12-02T06:54:21.689Z  
> **Full Technical Research:** [Backfill a Corrected Data Feed Without Double Counting](https://botslave.com/blog/corrected-feed-backfill-restatement)

## Summary

Apply a corrected supplier batch to loaded history: choose upsert, versioned append or a bounded rebuild, bound the blast radius, and prove the restatement closed.

## Operational Checklist & Key Takeaways

- the correction file itself, with the supplier's revision identity and the range it claims to cover;
- a statement of what the revision supersedes: an earlier revision, a date range, or "this replaces the load from the fourteenth";
- the key, and evidence that it is unique in this file — the distinct-key count against the row count;
- the acceptance rule the first load used for that range, because a correction judged against a different rule is not a correction;
- the intake reconciliation for the original load, so the corrected set can be compared with what was accepted the first time;
- the reports, extracts and downstream tables already produced from the range, each with an owner;

## Architecture & Playbook Outline

- The correction is a decision, not a button
- Inputs, outputs and units before you touch loaded history
- Three apply modes and what each one costs
- Bounding the blast radius of a rebuild
- Original asset: the restatement register and its closure check
- Failure handling and the tradeoffs behind it
- Acceptance checks before you sign off a restatement
- Where this sits next to the rest of the build
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Correction class | Defensible mode | Bound the buyer must state | Stop condition |
| --- | --- | --- | --- |
| Values changed inside unchanged logic; key unique in the file | Upsert by key | the set of keys named in the file | key duplication found in the file, or the acceptance rule differs from the first load |
| The first load's logic or mapping was wrong for the range | Versioned append, or a bounded rebuild | the range; and the version rule if appending | consumers cannot resolve which version is current |
| Rows must disappear rather than change | Versioned append with an explicit deletion state, or a rebuild | the deletion rule and its recipient list | the deletion rule is "whatever the file omits" |
| Scope genuinely unknowable from the file | Bounded rebuild of a stated window | the window and the model closure | the closure contains a model with no named owner |

| Column | Holds | Why it exists |
| --- | --- | --- |
| restatement_id | an identifier for this apply | the reference every later question cites |
| correction_revision, supersedes | the supplier's revision identity and what it replaces | separates a correction from a second delivery |
| key_name, key_distinct_count, key_row_count | the key, and its uniqueness evidence measured on this file | catches the duplicate-key case before the apply |
| window_start, window_end, cut_off | the range, and the instant after which arrivals belong to the next row | bounds the restatement |
| apply_mode | upsert, versioned append or bounded rebuild | the decision, recorded |
| pre_apply_state_ref | where the range's prior state is kept | answers "what did we report, and on what?" |
| downstream_objects | every object refreshed, with its owner | the blast radius, named |
| approver_role | the role that authorised this mode | consequence matched to authority |
| counts_in, counts_out | file rows, distinct keys, changed, unchanged, new, rejected, deleted | the closure arithmetic |
| closure_statement | the identity that must hold, written out | the check a reviewer re-runs |
| reports_affected, recipients | outputs produced from the window, and who received them | the re-issue list, owned by a person |
| owner, closed_at | the role that answers for the row, and when it closed | nothing stays open by silence |

| Failure | What it looks like | Register response | Tradeoff |
| --- | --- | --- | --- |
| Correction applied to a wider range than it covers | records outside the file are blanked or reverted | window fixed in the file's own terms, plus a check that unmatched rows are untouched | a narrow window leaves neighbouring errors in place |
| Key not unique in the correction file | two destination rows for one key, and no error | distinct-key count measured before the apply; duplicates quarantined with a reason | de-duplication needs a written rule for which row wins |
| Late correction during a running rebuild | the same range restated twice | re-entry rule naming which row a late file joins | a strict rule delays an urgent fix |
| Retry of the apply job | the same file applied a second time | request identity and run time recorded, so a repeat is recognisable | idempotency is documented as holding "for some interval", so a late retry is a new request to reason about |
| Consumer cached the old value | the destination is right and the report is wrong | recipient list, with what was superseded, per register row | re-issuing costs reviewer time and recipient attention |
| Deletion implied but never stated | rows the file omits stay live | an explicit deletion rule, or a recorded decision to keep them | deleting on omission is a data-loss risk |
| Rebuild reaches an unowned downstream model | an unreviewed table is rebuilt | model closure listed with an owner per object | a narrower closure may leave a stale model behind |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Backfill a Corrected Data Feed Without Double Counting](https://botslave.com/blog/corrected-feed-backfill-restatement).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
