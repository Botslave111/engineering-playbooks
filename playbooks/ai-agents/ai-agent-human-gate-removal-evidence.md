---
title: "Removing a Human Gate: What Evidence an Agent Action Class Needs"
description: "A grant record for one agent action class: how much evidence a gate removal needs, the scope and expiry it must carry, and what puts the gate back."
canonical_url: "https://botslave.com/blog/ai-agent-human-gate-removal-evidence"
---

# Removing a Human Gate: What Evidence an Agent Action Class Needs

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-12-09T01:17:18.227Z  
> **Full Technical Research:** [Removing a Human Gate: What Evidence an Agent Action Class Needs](https://botslave.com/blog/ai-agent-human-gate-removal-evidence)

## Summary

A grant record for one agent action class: how much evidence a gate removal needs, the scope and expiry it must carry, and what puts the gate back.

## Operational Checklist & Key Takeaways

- A **run** is one execution from trigger to terminal state.
- A **gated decision** is one recorded outcome at the gate: approved as proposed, approved with a change, rejected, or expired without a decision. It is the denominator of the trial.
- An **unattended execution** is one run in which the action class was performed with no person in the loop. It is the unit the grant authorises, and it is not the same count as the gated decision that preceded it.
- A **reviewer-minute** is one minute of one person's attention. It is the cost the withdrawal is meant to remove, and it belongs in the record so the change can be checked afterwards.
- An **incident** is one unattended execution whose result had to be reversed, corrected or explained to somebody outside the team. It is not the same unit as a disagreement at the gate, and not the same unit as a failed request.
- A **re-gate event** is one recorded action that restores human approval for the class, with a reason code and a time. It is the unit that proves the withdrawal was reversible.

## Architecture & Playbook Outline

- A gate is a control, and removing it has to move the control somewhere
- Seven terms this decision needs before any number appears
- What "enough evidence" means when no source hands you a threshold
- Original asset: the trial ledger, the grant record and the re-gate register
- Worked example: a credit-note class with 612 decisions and zero incidents
- Failure handling and the tradeoffs behind it
- Acceptance checklist before you sign a withdrawal
- Where this sits next to the rest of the work
- What makes this a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Column | Holds |
| --- | --- |
| trial_id, decision_id | which trial, which gated decision |
| action_class, operation, target_system | what was proposed, in the class's own vocabulary |
| consequence_band | what a wrong version of this action costs, banded by the buyer |
| proposed_value, reviewer_outcome | the proposal, and approved as proposed, approved with change, rejected, or expired |
| changed_field | the field the reviewer altered, when that is what happened |
| evidence_check | the read-back or reconciliation that confirmed the result, or "none" |
| reviewer_minutes | the attention the decision consumed, measured on a sample |
| incident_flag, incident_note | whether the result had to be reversed or explained afterwards |
| decided_at, owner_role | when, and who answers for the row |

| Field | What it must state |
| --- | --- |
| action_class_definition | the operation, the systems and the boundary, in one sentence a reviewer can read back |
| scope_in, scope_out | what the grant covers, and the neighbouring cases it deliberately does not |
| trial_window, decisions_observed | the period, and the count with its unit |
| disagreements, incidents | the two counts, kept separate |
| bound_and_conditions | any arithmetic bound quoted, with the assumptions it depends on, or "none quoted" |
| independent_check | what confirms a result, and who may run it |
| downstream_limit | the cap or refusal the destination enforces, and its value |
| ceiling, period | the maximum unattended executions, and the period they are counted over |
| expiry, revoke_role | the lapse date, and the role that may restore the gate immediately |
| re_gate_triggers | the named conditions that restore approval without discussion |
| approver_role, signed_at | who accepted the record, and when |

| Trigger | Observed how | Restores |
| --- | --- | --- |
| A read-back differs from the intended value | the independent check | the gate for the whole class |
| A result is reversed or explained afterwards | incident_flag | the gate, or a narrowed class |
| The destination's operation, field or credential changes | the tool-contract review | the gate until re-accepted |
| The model, prompt or tool definition behind the class changes | the change record | the gate until the trial is re-run |
| Unattended executions exceed the ceiling | the destination's counter | the gate until the ceiling is re-set |
| The class's cases drift outside the tested boundary | sampling of unattended runs | the gate until the boundary is re-drawn |
| The expiry date passes with no renewal | the calendar | the gate, by default |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Removing a Human Gate: What Evidence an Agent Action Class Needs](https://botslave.com/blog/ai-agent-human-gate-removal-evidence).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
