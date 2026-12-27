---
title: "When the System Has No API: Integration, File Exchange or UI Automation"
description: "Decide how to automate a handoff into a system with no API: compare integration, file exchange and UI automation, and accept the route on evidence."
canonical_url: "https://botslave.com/blog/automating-system-with-no-api"
---

# When the System Has No API: Integration, File Exchange or UI Automation

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-12-02T11:51:19.783Z  
> **Full Technical Research:** [When the System Has No API: Integration, File Exchange or UI Automation](https://botslave.com/blog/automating-system-with-no-api)

## Summary

Decide how to automate a handoff into a system with no API: compare integration, file exchange and UI automation, and accept the route on evidence.

## Operational Checklist & Key Takeaways

- the trigger: what makes a record exist, and where that list can be read independently of the automation;
- the record: the fields that must land, and which of them the destination validates;
- the volume: records per day or per week, kept separate from attempts and runs, with the period they cover;
- the cut-off: the time of day, or the point in the month, by which the business needs the record in place;
- the permission: what the system owner has agreed in writing, or the plain fact that nothing is written yet;
- the confirmation: the artefact that proves the write landed, and who can query it;

## Architecture & Playbook Outline

- Three routes, and the document that makes each one real
- The route decision table
- Inputs, outputs and units
- What "confirmed" has to mean
- Original asset: the route acceptance pack
- Failure handling and the tradeoffs behind it
- Acceptance checks before you commit to a route
- Where this sits next to the rest of the build
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| What the buyer must obtain | Direct integration | Vendor-documented file exchange | UI automation |
| --- | --- | --- | --- |
| Permission and scope, in writing | The authentication method, the exact permission scope the task needs, and who at the vendor confirms the account is entitled to it | The documented format, the direction of the exchange, and the account or channel permitted to use it | A statement from the system owner that automating this interface is acceptable, for this task and this account |
| Credential custody | A credential scopeable to the integration, rotatable, with a named owner role | Ownership of the transfer account or mailbox, who may read the staged file, and its retention | Same discipline, but the credential is often a person-shaped login: custodian role, rotation step, rule for when the person leaves |
| Machine and session dependency | The dependency sits in the vendor's service rather than in a screen your operator has open | A scheduled job, a place to stage files, and a rule for a file that arrives twice | Ask the product vendor in writing what a run requires; this page asserts none of it |
| Change sensitivity | The announcement channel and the deprecation policy: how much notice you get | How a format change is announced and how versioning is signalled in the file name or header | Highest of the three in this table's reading, because the surface is the interface: name who tells you, and who re-accepts the workflow after a change |
| Failure visibility | An error response per record, and whether the surface lets you read the record back | The rejection report, and the artefact that confirms the load | Weakest by default, because the automation records what it did; the destination's state is a separate question that needs its own read-back |
| The disqualifier | No documented surface, or a permission scope wider than the task | No documented format, or an import that reports only totals | No permission in writing, or no way to confirm afterwards that the write landed |

| Column | Holds |
| --- | --- |
| run_id, route, window_start, window_end | which run, which route, and the bounded window with its cut-off |
| record_key | the identifier the destination will use, plus the source's own identifier |
| offered_source | where this record came from, so the run has a denominator it did not write itself |
| idempotency_key | the value that makes two attempts at the same record resolve to one outcome |
| attempt_count, first_attempt_at, last_attempt_at | how many tries, and when |
| destination_reference | the identifier the destination returned or now shows |
| confirmation_source, confirmed_at | which kind of confirmation was used, and when |
| state | confirmed_landed, duplicate_suppressed, destination_rejected, unresolved_at_cutoff, rejected_before_write, or never_attempted |
| reason_code, owner_role | why the record is not confirmed, and which role answers for it |
| reviewer_minutes | the minutes a person spent on this record, when one did |

| Failure | How it shows up | Pack response | Tradeoff |
| --- | --- | --- | --- |
| Permission assumed, never written | the route works in a demo, and the question arrives afterwards | obtain the written statement before the build | asking a vendor can be slow, and the cautious answer is sometimes no |
| Interface or format changes without notice | the run fails, or worse, lands values in the wrong field | a named owner for change notices, and a re-acceptance step after any change | the owner must be a role that still exists at month end |
| Partial write reported as success | destination half-updated, run green | confirmation from the destination, not the route | every confirmation costs a read |
| Retry duplicates a write | two records for one key | an idempotency key and a duplicate-suppressed state | the key must be stable across attempts, which is a design decision rather than a default |
| Credential custodian leaves | the route stops, or keeps running under a departed person's login | custodian role, rotation step, handover record | rotation interrupts runs unless scheduled |
| Never-attempted records | nothing fails and nothing is logged | reconcile against the source list | the reconciliation needs a denominator somebody else owns |
| Refusals without reasons | an exception queue nobody can clear | reason codes and owner roles | more codes to maintain |
| Manual fallback retired early | the route fails and there is no way back | keep the manual step until the ledger says otherwise | keeping two paths alive costs attention |
| No usable confirmation | nobody can say whether the write landed | accept a weaker confirmation only with the trade recorded in writing | the buyer carries the risk the artefact cannot cover |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [When the System Has No API: Integration, File Exchange or UI Automation](https://botslave.com/blog/automating-system-with-no-api).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
