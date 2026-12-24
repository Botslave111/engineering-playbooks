---
title: "Approval Routing: Who May Approve, and What to Do When Nobody Can"
description: "Approval routing you can defend: eligible approvers and quorum, recorded delegation, expiry, escalation, and a ledger proving every request reached a decision."
canonical_url: "https://botslave.com/blog/approval-routing-eligibility-delegation"
---

# Approval Routing: Who May Approve, and What to Do When Nobody Can

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-12-04T06:40:15.890Z  
> **Full Technical Research:** [Approval Routing: Who May Approve, and What to Do When Nobody Can](https://botslave.com/blog/approval-routing-eligibility-delegation)

## Summary

Approval routing you can defend: eligible approvers and quorum, recorded delegation, expiry, escalation, and a ledger proving every request reached a decision.

## Operational Checklist & Key Takeaways

- the request classes, and which one a given request belongs to;
- for each class, the eligible roles or groups, stated as roles rather than as people;
- the quorum rule per class, and whether it is one-of or all-of;
- the enforcement reference: which setting or assignment actually decides who may act in each tool;
- the self-approval rule, and where it is enforced;
- the delegation rule: who may delegate, to whom, for which class, and for how long;

## Architecture & Playbook Outline

- Eligibility, quorum and the right to act are three different things
- Delegation is an action by a named actor, so it needs its own record
- When the eligible set is empty
- Inputs, outputs and units
- Original asset: the routing contract and the age/escalation ledger
- Worked example: one week, three ways a request disappears
- Failure handling and the tradeoffs behind it
- Acceptance checks before you sign
- Where this sits next to the rest of the work
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Field | What it records |
| --- | --- |
| request_class | a stable name for the class, with the condition that puts a request in it |
| eligible_set | the roles or groups that may decide, as roles rather than people |
| quorum_rule | one-of, all-of, or a named count, stated per class |
| enforcement_ref | the setting, authorisation or role assignment that actually decides who may act |
| self_approval_rule | allowed or not, and where it is enforced |
| delegation_rule | who may delegate, to whom, for which class, and for how long |
| expiry_rule | the window, its clock basis, the timezone, and the next step after expiry |
| escalation_owner | the role that receives an aged request, and the age that triggers it |
| terminal_states | the named states a request may end in, including refused before routing |
| ledger_ref | where the ledger lives, and which role may write to it |
| acceptance_identity | the arithmetic that must close, written out in full |
| owner_role | the role, not the person, that answers for this class |

| Column | What it records |
| --- | --- |
| request_id, request_class, attempt | which request, which class, which routing attempt |
| offered_source | where the request came from, so the ledger has a denominator it did not write itself |
| routed_at, routed_to | when the request was assigned, and to which eligible actor or group |
| quorum_required, decisions_recorded | the rule that applied, and how many decisions exist |
| decided_by, delegation_id | the actor who decided, and the delegation record that made them eligible |
| decided_at, age_minutes | the decision instant, and the age of the request when it was made |
| expiry_at, expired_at | the declared window end, and when the request was marked expired |
| escalated_to, escalated_at | the role that received it, and when |
| terminal_state | decided, expired, escalated_open, refused_before_routing, awaiting_within_window, or never_routed |
| reason_code, owner_role, closed_at | why the request sits where it does, who answers, and when it stopped moving |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| Eligible set empty for a class | the request waits forever and every status reads "pending" | declare an empty-set state with an owner, and name a deputy role per class | a deputy is a standing permission that must itself be reviewed |
| Declared approver list trusted as enforcement | the list says two roles, and one person can act | record the enforcement reference per tool, and test it with a real assignment | testing enforcement needs a writable scope the system owner agreed |
| Delegation recorded in chat | authority is real in practice and absent from the record | a delegation record with class, window and revoker | delegation becomes a small administrative task, every time |
| Request cancelled and re-issued with a new approver | two request identities for one business object | link the second request to the first, and keep one business key | the ledger needs a key that survives re-issue |
| One-of quorum read as all-of, or the reverse | release is either too fast or permanently blocked | state the quorum per class, and compare decisions recorded to quorum required | per-class rules are more to maintain than one global setting |
| Expiry treated as a retry | the same request is re-sent, and the record shows two | make expiry terminal, with resubmission under a new identity | resubmission costs the requester another action |
| Escalation to a role that is also vacant | the aged request moves sideways and ages further | name an escalation owner with a deputy, and alert on age rather than on status | somebody receives an alert they cannot always act on |
| Clock basis unstated | two reviewers defend different expiry times, both correctly | declare the window and its timezone in the contract | one more field to fill in per class |
| Ledger written by the workflow alone | the shortfall is arithmetically invisible | take the offered count from a source the workflow does not write | an independent count can disagree, and the disagreement is the finding |
| Self-approval allowed by default | the only evidence is the decision record, after the fact | state the rule per class, and check where it is enforced | blocking self-approval in a small team can stop work entirely |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Approval Routing: Who May Approve, and What to Do When Nobody Can](https://botslave.com/blog/approval-routing-eligibility-delegation).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
