---
title: "Re-Running a Workflow After an Outage: Which Steps Are Safe to Replay"
description: "An outage leaves work half-done. Classify each step by side effect, choose re-run, reconcile or compensate, and prove one effect per record in a replay ledger."
canonical_url: "https://botslave.com/blog/rerun-workflow-after-outage-safe-steps"
---

# Re-Running a Workflow After an Outage: Which Steps Are Safe to Replay

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-12-11T01:19:56.131Z  
> **Full Technical Research:** [Re-Running a Workflow After an Outage: Which Steps Are Safe to Replay](https://botslave.com/blog/rerun-workflow-after-outage-safe-steps)

## Summary

An outage leaves work half-done. Classify each step by side effect, choose re-run, reconcile or compensate, and prove one effect per record in a replay ledger.

## Operational Checklist & Key Takeaways

- A **step** is one named unit of work in the workflow, with an input, an action and an output. It is the unit a replay decision is made over.
- An **effect** is one externally visible change produced by a step: an object created, a message delivered, money moved, a state changed in another system. It is the unit duplication is counted in.
- A **business record** is the thing the business cares about — one order, one invoice, one enquiry, one ticket. It may pass through every step, and it is the unit the backlog is counted in.
- An **attempt** is one execution of a step for one record. Attempts are what logs contain, and they are not the unit of anything a buyer asks about.
- A **replay** is an attempt that repeats a step for a record that was already attempted during the outage window.
- A **duplicate** is a second effect where one was intended, whether or not anybody pressed anything.

## Architecture & Playbook Outline

- A workflow is not one operation, and "re-run" is not one decision
- Fix the units before anybody re-runs anything
- Classify each step by what it leaves behind
- Three dispositions, and the evidence each one requires
- Original asset: the replay ledger and the exception register
- Worked example: 138 records in flight, and the number that never appears in a run log
- Failure handling and the tradeoffs behind it
- Acceptance checklist before the backlog is released
- Where this sits next to the rest of the work
- What this page does not settle
- What a feasibility conversation needs
- Sources
- Related research

## Reference Snippets & Decision Tables

| Side-effect class | What a repeat does | Default disposition | Evidence needed before it is released |
| --- | --- | --- | --- |
| Read or compute | nothing persists | re-run freely | none beyond a normal run |
| Keyed upsert into a store you control | lands on the same record if the key is the business key | re-run, after one observed test | the key definition, and one duplicate attempt that left the row count unchanged |
| Create without a caller-supplied dedupe key | appends a second object | reconcile first | a read of the destination by business key, plus that destination's documented behaviour |
| Message to a person or partner outside your control | cannot be unsent | reconcile, then correct with approval | the sent record, the recipient list, and who may authorise a correction |
| Money movement or a reversible business commitment | a second charge or a second credit | compensate, never blind re-run | an approval record with scope and expiry, and a read-back that the reversal landed |
| Destructive or irreversible | the object is gone | do not replay; escalate | a named role, and a written reason |

| Column | What it holds |
| --- | --- |
| outage_id, step_id | which incident, which step |
| record_key | the business key — order number, invoice id, ticket id — never the request id |
| effect_class | read, keyed upsert, create, message, money, destructive |
| last_attempt_at, last_attempt_result | when it was tried, and what came back: success, explicit error, timeout, no attempt |
| remote_state_at_reconcile | what the destination actually held, and the instant it was read |
| disposition | re-run, reconcile, compensate or hold |
| evidence_ref | the documented behaviour and the read that justify the disposition |
| decided_by_role, decided_at | the role under the rule, and when |
| duplicate_ref | the second effect found, prevented or already delivered |
| approval_ref, reversal_readback | who authorised a compensation, and what confirmed it landed |
| state | replayed-clean, reconciled-no-action, compensated, repaired, held, never attempted |
| owner_role, next_review_at | who answers for the row, and when it is looked at again |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| Retry logic inside the workflow with no per-record ledger | duplicates appear after a "successful" catch-up | key the ledger by business record before the first retry | an extra write per attempt |
| A success response read as task completion | green report, missing or doubled effects | count effects at the destination, not requests in the log | each check costs a call |
| The denominator taken from the run log | "98% recovered" beside a customer complaint | count the backlog from the inbox or statement | an independent count can disagree, and that is the finding |
| Timeouts re-run as a batch | a second invoice, a second email | reconcile by business key first | reconciliation is slower than retrying |
| Compensation without approval | a reversal nobody can defend in a review | an approval record with scope and expiry per reversal | reversals queue behind a person |
| Compensation without a read-back | the reversal is assumed, the record still wrong | read the destination after the reversal | a second call per reversal |
| One dedupe key for a whole batch | the first record lands, the rest are swallowed | key per business record | key design becomes a decision, not a default |
| Re-running a step whose inputs changed during the outage | the replay processes a stale input set | re-validate the input as part of the replay | a slower, safer replay |
| Held rows with no owner | the row ages until somebody notices it in a report | owner role, reason code and an age trigger on every hold | somebody receives alerts they cannot always act on |
| The catch-up run competes with live traffic | the recovered records fail differently from the originals | decide priority and admission before starting | the backlog takes longer, deliberately |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Re-Running a Workflow After an Outage: Which Steps Are Safe to Replay](https://botslave.com/blog/rerun-workflow-after-outage-safe-steps).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
