---
title: "Supplier Bank-Detail Change Automation: Verify Before the Vendor Master Changes"
description: "A buyer's control design for supplier bank-detail change automation: evidence intake, independent callback, dual approval, effective-date gating and a reversible audit trail."
canonical_url: "https://botslave.com/blog/supplier-bank-detail-change-verification-automation"
---

# Supplier Bank-Detail Change Automation: Verify Before the Vendor Master Changes

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-24T06:44:57.117Z  
> **Full Technical Research:** [Supplier Bank-Detail Change Automation: Verify Before the Vendor Master Changes](https://botslave.com/blog/supplier-bank-detail-change-verification-automation)

## Summary

A buyer's control design for supplier bank-detail change automation: evidence intake, independent callback, dual approval, effective-date gating and a reversible audit trail.

## Operational Checklist & Key Takeaways

- [ ] A case exists before the vendor master is edited.
- [ ] The callback number came from the vendor master or an existing contact record, not from the request.
- [ ] The callback is logged with time, number source, person reached and outcome.
- [ ] A second channel was used where available, consistent with the IC3 recommendation.
- [ ] Every difference between the request and the record on file is written down, not resolved silently.
- [ ] Two named approvers reviewed the case; neither is the requester.

## Architecture & Playbook Outline

- The buyer problem: a change request that can move money
- What the public evidence does and does not establish
- The control boundary: read, verify, approve, write
- Inputs, outputs and assumptions for a verification case
- Original asset: the supplier bank-change verification pack
- Failure handling and the trade-offs behind each control
- Acceptance checks before the vendor master changes
- Where this fits with your other supplier controls
- Feasibility: what to send for a scoped review
- Sources
- Related research
- Related research

## Reference Snippets & Decision Tables

| Input | Example value | Why the case needs it |
|---|---|---|
| Case identifier | `SBC-2026-0042` | Stable reference across callback, approval and audit |
| Request channel and received time | email, 2026-11-18 09:14 | Shows where the request entered and when the clock started |
| Requester as presented | name, reply-to address, signature block | Preserves what the request claimed, without treating it as verified |
| Supplier master ID and legal name | `SUP-1042`, Example Components Ltd | Ties the case to one vendor record, not a free-text name |
| Bank details currently on file | bank name, account number, currency | Baseline for the diff and for the callback question |
| Proposed bank details | exactly as supplied, including formatting | The values that would be written; keep the raw form |
| Requested effective date | 2026-11-25 | Detects urgency pressure and orders the change against the payment run |
| Stated reason | "bank migration" | Context only; not evidence |
| Attachments | 2 PDFs, hashed at intake | Evidence to review, not proof of authenticity |
| Contact already on record | phone number used for previous supplier correspondence | The independent callback route recommended by the NCA |
| Open invoices and payment calendar | three invoices, next run 2026-11-21 | Defines what must be held while the case is open |
| Approver roster and delegation | two named approvers, one backup | Prevents an approval from being routed to the requester |
| Callback log | time, number source, person reached, outcome | The core verification evidence |
| Decision | approved, rejected or expired | A terminal state, not an open thread |
| Vendor-master diff | before and after values, effective date | Proves exactly what changed and when |
| Payment hold and release | hold ID, release time, releaser | Connects the record change to the money movement |

```
Request intake
  -> create case, hash attachments, read-only extraction
  -> look up supplier master record and contact already on file
  -> place payment hold on open invoices for that supplier
  -> independent callback to the number on file (not the request)
       -> supplier confirms?  -- no --> reject, keep vendor master unchanged
       -> supplier unreachable? -- yes -> keep hold, escalate, expire case
  -> second approval by a person who is not the requester
  -> stage vendor-master change with effective date
  -> verify the written values match the approved values
  -> release hold for payments due after the effective date
  -> export evidence bundle; close case
```

| Failure | Detection | Bounded response | Trade-off |
|---|---|---|---|
| Requester supplies the callback number | Number does not match the vendor-master contact | Do not use it; call the number on file | Slower, and the supplier may find it redundant |
| Callback unanswered | Attempts exhausted within the case window | Keep the payment hold, escalate, expire the case | Payment delay and supplier friction |
| Supplier confirms a change but the legal name differs | Name mismatch against the vendor master | Hold; request corrected evidence through the existing contact | False positives on legitimate rebrands |
| Approver unavailable | Approval queue ageing | Expire the case; do not auto-approve | Missed payment window |
| Duplicate cases for one supplier | Same supplier ID and proposed account fingerprint | One active case; link duplicates instead of re-running | Requires a dedupe key and an owner |
| Change requested during a payment run | Calendar conflict detected at intake | Place the hold before any write | Run may slip by a day |
| Post-write discrepancy found | Post-write comparison fails | Restore the captured pre-write values; open an incident | Rollback itself needs a tested path |
| Extracted field is uncertain | Confidence below the agreed threshold | Human review before the case proceeds | Review load rises with weak documents |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Supplier Bank-Detail Change Automation: Verify Before the Vendor Master Changes](https://botslave.com/blog/supplier-bank-detail-change-verification-automation).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
