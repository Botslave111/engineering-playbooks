---
title: "Business Automation Go-Live: Shadow Run, Failure Drills, First-Batch Reconciliation"
description: "A buyer's cutover pack for a business workflow: shadow-run equivalence on the same records, failure drills with a capped blast radius, and first-batch reconciliation before widening."
canonical_url: "https://botslave.com/blog/business-automation-go-live-shadow-run"
---

# Business Automation Go-Live: Shadow Run, Failure Drills, First-Batch Reconciliation

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-30T04:05:31.025Z  
> **Full Technical Research:** [Business Automation Go-Live: Shadow Run, Failure Drills, First-Batch Reconciliation](https://botslave.com/blog/business-automation-go-live-shadow-run)

## Summary

A buyer's cutover pack for a business workflow: shadow-run equivalence on the same records, failure drills with a capped blast radius, and first-batch reconciliation before widening.

## Operational Checklist & Key Takeaways

- **The control.** The current process, stated precisely: who does what, in which system, with which fields. "How we do it now" written from memory is not a control.
- **The candidate.** The workflow version under test, identified by a version or revision, not by "the new one".
- **The record set.** A named, bounded set of records with the selection rule and the date range. It should include the awkward ones: partial records, unusual formats, records that historically needed manual correction.
- **The field and outcome contract.** What counts as the same result. Field equality is not always the right test, because a normalised address or a rounded total may be equivalent for the business while differing as strings.
- **The mismatch owner.** One named person allowed to decide that a difference is acceptable, with the reason recorded beside the decision.
- **The rehearsal costs reviewer time.** A drill needs an operator, an observer and a person who owns the outcome, and reconciliation needs someone to close rows. That time is real and belongs in the scope, priced as work rather than assumed.

## Architecture & Playbook Outline

- The question the demo never answers
- Three evidence stages, one gate each
- Stage 1: Shadow equivalence on the same records
- Stage 2: Failure rehearsal with a capped blast radius
- Stage 3: First-batch reconciliation before widening
- The go-live test matrix
- Acceptance, failure handling and tradeoffs
- What this page does not settle
- Feasibility: what to send before a scoped review
- Sources
- Related research

## Reference Snippets & Decision Tables

| Stage | Question it answers | Evidence produced | Gate to leave the stage |
| --- | --- | --- | --- |
| Shadow equivalence | Does the candidate produce the same business result as the control on the same records? | A per-record comparison over a named record set, with every mismatch classified | Every mismatch is explained, fixed or accepted by a named owner in writing |
| Fault rehearsal | When a known failure class happens, does the workflow stop, notify and hand off correctly? | One drill record per failure class: what was induced, what happened, who acted | The class ends in a visible stop and a named owner, not a partial write |
| First-batch reconciliation | Did the first live batch match, and what happened to the parts that did not? | A ledger for batch one, closed row by row | No unexplained mismatch is still open when exposure widens |

| Class | What it means | Default next step |
| --- | --- | --- |
| Value mismatch | Same record, different value on a contracted field | Fix the mapping or the rule, then re-run the affected records |
| Missing in candidate | Control produced a record the candidate did not | Treat as a coverage gap, not a rounding error |
| Extra in candidate | Candidate produced a record the control did not | Check the dedupe and trigger rules before accepting it |
| Timing difference | Same record, different arrival time or order | Confirm the business tolerates the order, then record it |
| Unexplained | Nobody can say why the outputs differ | Blocks the gate until someone can |

| Failure class | Safe way to induce it | Pass signal | Stop condition |
| --- | --- | --- | --- |
| Source unavailable | Point the run at an unreachable or read-only source | Run stops before any write and alerts an owner | Partial write with a success status |
| Malformed input | Feed a record with a missing or wrong-typed key field | Record is quarantined with a reason and an owner | Record is written with a default value |
| Permission failure | Run with a credential that lacks the write scope | Clear failure, no silent fallback | Workflow continues with a reduced effect |
| Timeout and retry | Delay a downstream response past the timeout | One intended effect, not two | Duplicate created on retry |
| Throttling or rate limit | Send a burst above the target's stated limit, in a sandbox or against a test account | Run backs off, queues the work and reports the delay, with no record dropped | Records are skipped silently, or the run retries without a bound |
| Downstream rejection | Submit a record the target system will reject | Rejection is captured with the target's own reason | Rejection is dropped or retried forever |
| Partial completion | Fail the last of several steps | Earlier effects are visible, owned and recoverable | Run reports success while steps are missing |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Business Automation Go-Live: Shadow Run, Failure Drills, First-Batch Reconciliation](https://botslave.com/blog/business-automation-go-live-shadow-run).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
