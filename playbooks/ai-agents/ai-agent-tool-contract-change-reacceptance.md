---
title: "Vendor API Breaking Change: Re-Accept Your AI Agent's Tool Contract"
description: "A vendor ships a breaking API change and the agent still reports success. Build a tool-contract register, diff the spec, replay the calls, re-accept on evidence."
canonical_url: "https://botslave.com/blog/ai-agent-tool-contract-change-reacceptance"
---

# Vendor API Breaking Change: Re-Accept Your AI Agent's Tool Contract

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-12-03T01:21:19.819Z  
> **Full Technical Research:** [Vendor API Breaking Change: Re-Accept Your AI Agent's Tool Contract](https://botslave.com/blog/ai-agent-tool-contract-change-reacceptance)

## Summary

A vendor ships a breaking API change and the agent still reports success. Build a tool-contract register, diff the spec, replay the calls, re-accept on evidence.

## Operational Checklist & Key Takeaways

- the vendor's release notes for the version you are moving to, read operation by operation;
- the register as it stood on the day you accepted the workflow, with dates;
- a redacted capture of calls the agent constructed, taken from a test tenant or from inputs you own;
- a test tenant or test account that the system owner has agreed may be written to, and the scope of what may be written;
- the credential for the replay, narrower than the production credential, with a custodian role;
- the read-back query for each write operation, and who can run it;

## Architecture & Playbook Outline

- A breaking change is a change to the contract, not to the endpoint
- The tool-contract register: one row per operation, not per vendor
- Inputs, outputs and units
- Spec-diff triage: close what you can without a test
- Argument-level replay: regenerate the call, then read the record back
- Worked example: one release, nine operations, forty cases
- Where a replay can lie to you
- Stop conditions before writes are re-enabled
- Acceptance checks
- Where this sits next to the rest of the build
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Column | Holds | Form |
| --- | --- | --- |
| contract_id | a stable identifier for this operation in this workflow | text |
| tool_and_operation | vendor, operation name, and whether the call reads or writes | text |
| accepted_version | the version this workflow was accepted on, named the way the vendor names it | version string |
| version_source | how the version is set for this call: request header, account default, per-request field, or unknown | enum |
| caller_scope | the credential's permissions, stated as scopes rather than as a person | list |
| arguments_required | every argument the operation requires, with its type | field list |
| arguments_we_send | the subset your agent constructs, including any it fills from defaults in its own prompt | field list |
| enums_relied_on | enumerated values your logic tests against | value list |
| rules_relied_on | validation rules your constructed values must satisfy | rule list |
| success_evidence | what the vendor returns when it accepts the call | artefact |
| read_back_query | the call that shows the written record in the state you asked for | query |
| change_channel | where this vendor announces changes, and the role subscribed to it | text plus role |
| owner_role | the role, not the person, that answers for this row | role |
| reacceptance_state | accepted, in_review, blocked or unknown, with a date | enum plus date |
| last_verified_at | when this row was last proven by a call | instant |

| Change class | What it can break in an agent | Register column that answers it | Legitimate closure |
| --- | --- | --- | --- |
| An operation removed | every call to it, immediately | tool_and_operation | re-point or retire the workflow step |
| A parameter or response field removed or renamed | the arguments that used it, and the parsing that read it | arguments_we_send, success_evidence | not_affected if neither is used |
| A new required parameter | every call that omits it | arguments_required | none; this class always needs work |
| An optional parameter became required | the subset of calls that omitted it | arguments_we_send | not_affected if the agent always sends it |
| A parameter or response type changed | comparisons, arithmetic and parsing on that value | enums_relied_on, rules_relied_on | not_affected if the field is unused |
| An enum value removed | the branch that tested for it | enums_relied_on | not_affected if the value never appears in the agent's logic |
| A new validation rule added | only the constructed values outside the rule | rules_relied_on | none until the value distribution is checked |
| Authentication or authorization changed | every call, and possibly the credential's scope | caller_scope, version_source | none; re-issue a call before anything else |

| Ledger column | Holds |
| --- | --- |
| replay_id, contract_id, case_id | which replay, which operation, which input scenario |
| old_version, new_version | the two versions, named as the vendor names them |
| version_source | how the version was set for this call |
| arguments_constructed | the request body with secrets redacted |
| validation_result | pass or the specific failed requirement, per rule |
| response_status | the status the vendor returned |
| response_shape_diff | fields added, removed or retyped, against the register |
| read_back_result | the field values the destination shows after the write |
| state | confirmed, landed_divergent, rejected_with_reason, rejected_before_call, or never_attempted |
| reviewer_minutes, owner_role, decided_at | the cost, the owner, and when the row closed |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Vendor API Breaking Change: Re-Accept Your AI Agent's Tool Contract](https://botslave.com/blog/ai-agent-tool-contract-change-reacceptance).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
