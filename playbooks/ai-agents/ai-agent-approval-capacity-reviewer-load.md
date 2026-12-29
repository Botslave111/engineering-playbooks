---
title: "AI Agent Approval Capacity: Size the Human Gate Before You Sign"
description: "Size the reviewer load for an agent pilot: gated decisions per day, minutes per approval, a rubber-stamp sample, and stop conditions before widening."
canonical_url: "https://botslave.com/blog/ai-agent-approval-capacity-reviewer-load"
---

# AI Agent Approval Capacity: Size the Human Gate Before You Sign

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-12-02T02:25:19.313Z  
> **Full Technical Research:** [AI Agent Approval Capacity: Size the Human Gate Before You Sign](https://botslave.com/blog/ai-agent-approval-capacity-reviewer-load)

## Summary

Size the reviewer load for an agent pilot: gated decisions per day, minutes per approval, a rubber-stamp sample, and stop conditions before widening.

## Operational Checklist & Key Takeaways

- **Environment**: which systems the agent reads and which it would write to, described by system type and role rather than by credential.
- **Current tooling**: what holds the queue today — a shared inbox, a ticketing tool, a spreadsheet, a review screen inside your own application — and who looks at it.
- **The decision the agent would influence**: the specific judgement, the rule it is judged against, and the field a reviewer needs in order to disagree with the agent.
- **Permitted scope**: which records may be inspected for a first pass, which must be redacted, and which systems are out of bounds.
- **Desired output**: whether you want the worksheet filled from your own history, a re-judge ledger design, or a written stop-condition set for the widening decision.
- Botslave, How we work: https://botslave.com/how-we-work (fetched 2026-12-02). Quoted: "Where an error would be expensive, the workflow stops at a gate and waits for approval instead of guessing."

## Architecture & Playbook Outline

- The gate is a control somebody has to staff
- What one review-day can judge: the approval-load worksheet
- Worked example: four classes, one review-day, one honest shortfall
- The blind re-judge: proving the approval is not a rubber stamp
- Six stop conditions before you widen the gate
- Where this sits next to the rest of the build
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Column | Holds | Unit |
| --- | --- | --- |
| decision_class | the family of gated decisions, named by the business action rather than by the tool | text |
| gated_decisions_per_day | how many decisions of this class the agent is expected to present in a working day | decisions/day |
| minutes_per_decision | reviewer-minutes one decision of this class consumes, timed on your own sample with the evidence the gate actually shows | reviewer-minutes/decision |
| reviewers_per_decision | how many people must each read the decision before it passes | integer |
| class_minutes_per_day | gated_decisions_per_day multiplied by minutes_per_decision | reviewer-minutes/day |
| priority_class | mandatory (may not wait), bounded (may wait to a stated cut-off), or discretionary (may wait or be dropped with a record) | enum |
| deferral_deadline | the instant after which a deferred decision becomes an incident, with the role that owns it | rule |
| evidence_shown | the fields the reviewer sees at the gate, listed | list |
| deciding_field | the single field without which nobody can judge this class correctly | field name |
| corroborating_evidence | fields that make a decision faster or safer to check but do not decide it | list |
| owner | the role, not the person, that answers for this class | role |
| stop_condition | what makes this class unsafe to run at all | statement |

| Class | Gated decisions/day | Reviewer-minutes/decision | Reviewers | Class minutes/day | Priority |
| --- | --- | --- | --- | --- | --- |
| Refund above threshold | 24 | 5 | 1 | 120 | mandatory |
| Supplier bank-detail change | 10 | 8 | 2 | 80 | mandatory |
| Outbound customer reply | 40 | 2 | 1 | 80 | bounded, 4 hours |
| Exception clearing | 6 | 10 | 1 | 60 | bounded, next business day |
| **Total** | **80** | — | — | **340** | — |

| Column | Holds |
| --- | --- |
| sample_id, window_start, window_end | which approval, from which stated window |
| decision_class | the Table A row the approval belongs to |
| evidence_complete | whether the deciding field for that class was present at the gate |
| evidence_missing_field | which deciding field was absent, when one was |
| corroboration_present | whether the corroborating evidence was available, kept separate from the deciding field |
| independent_verdict | the second reviewer's verdict, recorded before seeing the original |
| agreement | agree, unsupported, or undecidable |
| reviewer_minutes | your own timing for the item, if you took one |
| disagreement_owner | the role that must resolve an unsupported verdict |
| action | what changes as a result: evidence added, class re-scoped, reviewer retrained, or gate removed |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [AI Agent Approval Capacity: Size the Human Gate Before You Sign](https://botslave.com/blog/ai-agent-approval-capacity-reviewer-load).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
