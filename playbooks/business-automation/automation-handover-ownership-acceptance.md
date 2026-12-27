---
title: "Automation Handover: Who Owns and Maintains It After Launch"
description: "A buyer's acceptance test for workflow automation handover: named owners, account transfer, a usable runbook, a failure drill and an explicit support scope."
canonical_url: "https://botslave.com/blog/automation-handover-ownership-acceptance"
---

# Automation Handover: Who Owns and Maintains It After Launch

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-23T12:05:23.359Z  
> **Full Technical Research:** [Automation Handover: Who Owns and Maintains It After Launch](https://botslave.com/blog/automation-handover-ownership-acceptance)

## Summary

A buyer's acceptance test for workflow automation handover: named owners, account transfer, a usable runbook, a failure drill and an explicit support scope.

## Operational Checklist & Key Takeaways

- a workflow inventory: how many workflows are in scope, what each one does, and which are production;
- the current business owner and technical owner for each, or an explicit "unassigned";
- access categories: who can change production and whose credentials are in use, described by category and never as credentials themselves;
- the runbook status: location, the last time a human followed it, and known gaps;
- a short failure history: what broke in the last period, how it was noticed and who responded;
- the support scope you want, and the decision owner who can approve a change.

## Architecture & Playbook Outline

- A handover is an ownership transfer, not a file transfer
- Maintenance is four different jobs
- Define the ownership split before the final invoice
- The five-part handover acceptance test
- Run a failure drill before you accept
- Failure modes and the trade-offs behind them
- What this page does not settle
- Feasibility: what to send before a scoped review
- Sources
- Related research
- Related research

## Reference Snippets & Decision Tables

| Layer | The question it answers | Typical trigger | Evidence it happened |
|---|---|---|---|
| Run | Is the workflow executing, and did the output arrive? | Schedule, alert, missing delivery | Run log, delivery receipt, monitoring record |
| Change | Should the workflow change because an input, mapping or rule changed? | Source format change, new field, new approval rule | Change record with approver and test evidence |
| Fix | What happens when it fails, and who is allowed to correct it? | Error, exception, wrong output | Incident record, owner, resolution note |
| Retire | How is it switched off, and what happens to its access and data? | Replacement, end of process | Decommission record, revoked access, retained-data decision |

| Field | Example | Why it matters |
|---|---|---|
| `workflow_id` | `po-intake` | Names the process, not the tool |
| `business_owner` | named person | Decides whether the output is still wanted |
| `technical_owner` | named person | Decides whether the system is still sound |
| `escalation_route` | named person to named person | Answers "who now?" at 07:00 |
| `run_schedule` | times and time zone | Makes "it did not run" checkable |
| `monitoring_source` | log, alert or delivery receipt | Defines how a failure becomes visible |
| `runbook_location` | link | Must be reachable by the operator, not the builder |
| `runbook_last_verified` | date | Records when a human last followed it |
| `access_holder` | role, not password | Shows who can change production |
| `change_approver` | named person | Prevents silent scope changes |
| `support_scope` | written reference | Separates included work from new work |
| `retirement_plan` | short reference | Prevents orphaned access and data |

| # | Check | Evidence to accept | Reject if |
|---|---|---|---|
| 1 | Named owners | A named business owner and a named technical owner, each with a written escalation route | The answer is "the team", a ticket queue with no accountable person, or "the vendor" |
| 2 | Account transfer | The buyer's organisation holds the workflow and its credentials, the access list is written, and the old builder's access is revoked or rotated | The builder's personal account retains admin, or credentials were sent in a chat message |
| 3 | Usable runbook | The buyer's own operator can start, stop, verify and recover the workflow using the document alone | The runbook is a build log, a screen recording, or a document only the builder can interpret |
| 4 | Failure drill | A witnessed walkthrough on a non-production copy where the operator recognises a failure, finds the owner and follows the recovery path | The handover only demonstrates the happy path |
| 5 | Explicit support scope | A written statement of what is included, what is excluded, who approves changes and how a request is raised | Support is a verbal promise, or the scope is "everything" |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Automation Handover: Who Owns and Maintains It After Launch](https://botslave.com/blog/automation-handover-ownership-acceptance).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
