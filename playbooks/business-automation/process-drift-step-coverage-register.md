---
title: "Process Drift After Go-Live: Which Steps Still Reach the Automation"
description: "The process changed after go-live and the automation still reports success. Build a step-coverage register with an independent denominator and acceptance checks."
canonical_url: "https://botslave.com/blog/process-drift-step-coverage-register"
---

# Process Drift After Go-Live: Which Steps Still Reach the Automation

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-12-06T11:15:22.102Z  
> **Full Technical Research:** [Process Drift After Go-Live: Which Steps Still Reach the Automation](https://botslave.com/blog/process-drift-step-coverage-register)

## Summary

The process changed after go-live and the automation still reports success. Build a step-coverage register with an independent denominator and acceptance checks.

## Operational Checklist & Key Takeaways

- A **step** is one named unit of work with an input, an action and an output, performed by a person or by the workflow. It is the unit coverage is granted over.
- An **instance** is one execution of the workflow, from trigger to terminal state.
- A **trigger firing** is one event that should have created an instance. It is the unit used to find work that never entered at all.
- A **record** is one business object the process acts on, one invoice, one order, one enquiry, and it may pass through several steps.
- A **decision** is one recorded outcome at a gate: approved, rejected, held or expired.
- A **reviewer-minute** is one minute of one person's attention on a step that is still manual, and it is the unit that says whether a "temporary" manual step is affordable.

## Architecture & Playbook Outline

- A green instance answers a narrower question than the buyer is asking
- The step is the unit, and the denominator has to come from outside
- Inputs to fix before the first review
- Original asset: the step-coverage register
- Worked example: twelve steps, one month, four numbers that do not add up
- Failure handling and the tradeoffs behind it
- Acceptance checks before you rely on the register
- Where this sits next to the rest of the work
- What makes this a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Column | What it records |
| --- | --- |
| step_id, step_name | a stable identifier and the step's name as operators say it today |
| performed_by | workflow, person, or both, at the date of the review |
| upstream_system, downstream_system | what produces the input and what receives the output |
| input_artefact, output_artefact | the concrete object the step consumes and produces |
| evidence_of_execution | the record, message or status change that proves the step ran for a given record |
| coverage_state | one of the seven states above, with the date it was set |
| affected_count | instances or records that passed through this step in the stated period |
| open_question, owner_role | what is unresolved, and the role that answers for it |
| last_verified_at, next_review_at | when a person last checked, and when they must check again |
| change_note | what changed in the process or the workflow since the previous review |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| The denominator comes from the workflow | coverage is always near 100% and the month-end figure still will not tie | take the step list and the trigger count from sources the workflow does not write | an independent count can disagree, and the disagreement is the finding |
| The register is filled from memory | plausible rows, no evidence artefacts, no dates | walk the process with the people who perform it, one step at a time | the walkthrough costs hours from the people who are busiest |
| Engine health read as coverage | a healthy instance and a departed step in the same week | state, per step, which artefact proves execution | a per-step artefact costs work at build time |
| A new definition assumed to have moved running work | old instances follow old logic while the diagram shows the new one | record which definition each instance runs, with the date | version bookkeeping is tedious and belongs in the ledger, not in a person's head |
| A status renamed upstream | a branch stops matching and silently takes a default | map the allowed values, and count the ones that fall through | strict mapping produces more held records, which need an owner |
| A covered step with no evidence artefact | a success response is the only trace | add the artefact, or downgrade the state to silent | the honest state looks worse than the previous report |
| A manual step described as temporary | it outlives the person who called it temporary | record reviewer-minutes per period, and the role that owns the step | measuring minutes is intrusive and has to be agreed |
| The register reviewed once | it describes the process at one instant and ages silently | set a review interval and a next-review date per row | one more standing meeting somebody will try to cancel |
| The builder owns the register | it stops being updated when the engagement ends | name an owner role per step, recorded at handover | handover needs a person who will accept the role |
| Partial coverage reported as coverage | a defaulted value counts as a processed one | count affected records per state, not one blended percentage | more columns, and a report that is harder to quote |

| # | Check | How it is measured | Pass | Fail |
| --- | --- | --- | --- | --- |
| 1 | The step list came from a walkthrough, not from the workflow | compare the list against the workflow's own step names | steps that exist only in the walkthrough | two identical lists |
| 2 | Every step has exactly one coverage state | read the column top to bottom | no blanks, no dual states | "mostly covered" |
| 3 | Every covered step names an evidence artefact | pick one step and find the artefact for three records | three artefacts, or the state is silent | a success response offered as proof |
| 4 | The trigger count came from outside the workflow | find the source and the person who can produce it again | a repeatable query or count | a number only the workflow reports |
| 5 | The trigger identity closes | add the three terms and compare with the offered count | exact equality, or a named remainder | an unexplained difference |
| 6 | Each instance can be tied to a definition version | read one instance and its version | a version and a date per instance | "we redeployed, so it is current" |
| 7 | Renamed or extended value lists are mapped | inspect the mapping and count fall-throughs | a count of defaulted values | a default nobody counts |
| 8 | Reviewer-minutes on remaining manual steps are recorded | time a sample of the manual step for one week | minutes per period per step | "it is quick" |
| 9 | Every step has an owner role, named at handover | read the owner column | a role per row | a person's name, or a blank |
| 10 | A review interval and a next date exist per row | read the dates | a future date, and the last one | a register with no clock |
| 11 | The register survives the builder | ask the owner role to update one row unaided | one row updated correctly | "call the agency" |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Process Drift After Go-Live: Which Steps Still Reach the Automation](https://botslave.com/blog/process-drift-step-coverage-register).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
