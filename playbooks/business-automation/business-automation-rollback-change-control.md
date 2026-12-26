---
title: "Business Automation Rollback Plan: Change Control First"
description: "A buyer's write-safety contract for business automations: approval gates, idempotent retries, pre-write evidence and a tested rollback path."
canonical_url: "https://botslave.com/blog/business-automation-rollback-change-control"
---

# Business Automation Rollback Plan: Change Control First

> **Category:** Automation · **Area:** `business-automation` · **Published:** 2026-11-23T01:53:31.778Z  
> **Full Technical Research:** [Business Automation Rollback Plan: Change Control First](https://botslave.com/blog/business-automation-rollback-change-control)

## Summary

A buyer's write-safety contract for business automations: approval gates, idempotent retries, pre-write evidence and a tested rollback path.

## Operational Checklist & Key Takeaways

- the workflow and the tools it connects, including which steps write;
- one sample run or redacted record set, with the fields each step changes;
- the target systems and what each one documents as its delete, void or restore operation, if anything;
- how many records a typical run touches, and how often it runs;
- your current symptoms: duplicate records, wrong values, partial runs, or a recovery that was improvised;
- the approval model today, and who would own a rollback decision;

## Architecture & Playbook Outline

- Rollback belongs to each effect, not to the workflow
- The write manifest: what must exist before a consequential write
- Worked example: a three-step order flow that fails late (synthetic)
- Change control: the approval gate must name the diff
- Failure modes, and what each one demands
- Acceptance checks before production depends on the workflow
- Where this stops
- Related designs this page does not repeat
- Next step: one workflow, one manifest, one drill
- Sources
- Related research

## Reference Snippets & Decision Tables

| Effect class | What it means | Minimum evidence before the write | Who may approve |
|---|---|---|---|
| Reversible | The target system documents a delete or restore that returns the record to its prior state | A documented operation, a tested call, and the record identifier it needs | The workflow owner, with the test result attached |
| Compensatable | No true undo exists, but a second action can neutralise the first (a reversing entry, a corrective update, a replacement record) | A written compensation procedure and a rehearsal showing the end state | The process owner plus whoever owns the affected ledger or record |
| Human-review only | The effect cannot be undone or neutralised safely at machine speed | A named reviewer, a hold state, and a documented manual recovery path | The exception owner, before the write, not after |

| Field | Example value | Why it is needed | Required |
|---|---|---|---|
| `run_id` | `run-2026-11-23-a41` | Joins every system's changes to one execution | Yes |
| `step_id` | `step-3` | Locates the failure point in the flow definition | Yes |
| `action` | `update` | Distinguishes create, update, delete, send, charge | Yes |
| `target_system` | `crm` | Names the system whose state changed | Yes |
| `object_type` | `deal` | Narrows compensation to the right record type | Yes |
| `record_key` | `deal-10482` | The stable identifier the target system uses | Yes |
| `before_ref` | `snapshot://run-2026-11-23-a41/deal-10482` | Pointer to the prior values, or the values themselves when storage is allowed | Yes |
| `after_ref` | `snapshot://run-2026-11-23-a41/deal-10482/post` | Proof of what was written | Yes |
| `idempotency_key` | `sha256:9f2c...` | Ties retries to the same intended effect | Yes for create and update calls |
| `effect_class` | `compensatable` | Selects the recovery procedure | Yes |
| `approval_id` | `appr-2026-11-23-07` | Proves a human authorised this class of change | Yes for gated classes |
| `compensation` | `reversal-entry-v2` | Names the documented procedure, not an improvisation | Required for compensatable |
| `verification` | `readback-ok` | Records the independent read that confirms the write landed | Yes |
| `residual_risk` | `report already sent` | States what cannot be recovered | Yes |

| Step | System | Action | Record | Effect class | Recovery |
|---|---|---|---|---|---|
| 1 | Form store | read | `form-7731` | none | Nothing to undo |
| 2 | Billing | create | `inv-55821` | Compensatable | Issue a documented reversing entry, keep both records linked |
| 3a | CRM | update | `deal-10482` | Reversible, if the restore test passed | Restore the stored before-values to the same record |
| 3b | Reporting | append | `row-2026-11-23-0412` | Reversible, while the report is unpublished | Delete the row, or mark it superseded if the report has already been consumed |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Business Automation Rollback Plan: Change Control First](https://botslave.com/blog/business-automation-rollback-change-control).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
