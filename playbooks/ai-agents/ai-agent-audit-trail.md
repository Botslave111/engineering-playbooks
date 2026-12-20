---
title: "AI Agent Audit Trail: Prove What the Agent Did and Who Approved It"
description: "Design an audit trail for AI agents that take real actions: which fields to record, what to redact, how long to keep it, and how to prove it works."
canonical_url: "https://botslave.com/blog/ai-agent-audit-trail"
---

# AI Agent Audit Trail: Prove What the Agent Did and Who Approved It

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-11-30T06:20:33.457Z  
> **Full Technical Research:** [AI Agent Audit Trail: Prove What the Agent Did and Who Approved It](https://botslave.com/blog/ai-agent-audit-trail)

## Summary

Design an audit trail for AI agents that take real actions: which fields to record, what to redact, how long to keep it, and how to prove it works.

## Operational Checklist & Key Takeaways

- OWASP, LLM06:2025 Excessive Agency: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/ (fetched 2026-11-30). Quoted: "The following options will not prevent Excessive Agency, but can limit the level of damage caused:"
- OWASP, Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html (fetched 2026-11-30). Quoted: "It is important not to log too much, or too little."
- OpenTelemetry, GenAI spans: https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/gen-ai-spans.md (fetched 2026-11-30). Quoted: "This attribute is likely to contain sensitive information including user/PII data."
- OpenTelemetry, execute tool: https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/execute-tool.md (fetched 2026-11-30). Quoted: gen_ai.operation.name SHOULD be execute_tool.
- EU AI Act, Article 12: https://artificialintelligenceact.eu/article/12/ (fetched 2026-11-30). Quoted: "High-risk AI systems shall technically allow for the automatic recording of events (logs) over the lifetime of the system."
- Botslave, How we work: https://botslave.com/how-we-work (fetched 2026-11-30). Quoted: "Every automated step records what it did and why, so a human reviewing the work sees evidence, not a black box."

## Architecture & Playbook Outline

- The record is the control that survives the action
- Inputs, outputs and the four questions the record must answer
- Original asset: the per-tool-call evidence record
- Redaction: decide what must not be in the record
- Retention, separation and the review sample
- The reconstruction drill
- Failure modes, tradeoffs and stop conditions
- Where this sits next to the rest of the build
- What this page does not settle
- A feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| # | Field | What it holds | Owner | Pass condition | Stop condition |
| --- | --- | --- | --- | --- | --- |
| 1 | call_id | Stable identifier for one logical action, reused across retries | Agent platform owner | Appears in the record and in the target system's log | Absent on any consequential call |
| 2 | agent_version, instruction_version | Exact versions in force at execution | Agent owner | Both resolve to a stored revision | Either cannot be resolved |
| 3 | intent | One sentence of what the agent was trying to achieve | Agent owner | Written before execution | Reconstructed after the outcome was known |
| 4 | tool_name, operation | The invocation, named | Agent platform owner | Present on every call | A call exists without it |
| 5 | target_system, object_key | System of record and stable key of the object | System owner | Key resolves to exactly one object | Key missing or ambiguous |
| 6 | arguments_digest | Readable reduction of the arguments plus a hash of the full payload | Agent platform owner | Approver can tell what would change | Only a hash, with no readable form |
| 7 | policy_decision | Allowed, blocked or approval required, with rule version | Policy owner | Decision recorded before execution | Decision recorded after the outcome |
| 8 | approver_identity, approval_scope | Named approver, role, time, and what they actually saw | Business process owner | Payload hash matches what executed | Approval covers a different payload |
| 9 | execution_outcome | Result returned by the tool layer | Agent platform owner | Distinguishes success, retry and failure | Success reported for a partial write |
| 10 | downstream_confirmation | The target system's own record of the change | System owner | Independent of the agent's report | Only the agent's claim exists |
| 11 | side_effects | What else changed, including messages sent | Business process owner | Listed per call | An unexplained difference appears later |
| 12 | redaction_record | What was excluded, by which map version | Data protection owner | Map version named | Payload stored in the clear |
| 13 | retention_class | How long the record and any separate payload are kept | Data protection owner | Assigned per record | No class assigned |
| 14 | evidence_pointer | Trace or request identifier for raw technical evidence | Agent platform owner | Resolves at review time | Pointer rotted before retention ended |

| Value class | Treatment in the record | Reason |
| --- | --- | --- |
| Credentials, tokens, session identifiers | Never recorded; store a reference only | Reuse risk if the record is exported |
| Bank or payment card data | Masked or hashed; full value holds no reconstruction value | The recorded value is itself the harm |
| Customer message content | Digest in the record; payload separate and access-controlled | Reconstruction versus privacy |
| Free-text model output | Excluded by default until an opt-in is signed off | Flagged as likely to contain user and PII data |

| Failure mode | How it shows up | Tradeoff | Stop condition |
| --- | --- | --- | --- |
| Approval not bound to the exact call | A record saying someone approved, with no payload reference | Re-approval costs reviewer minutes | Do not widen scope until the binding exists |
| Content captured by default | Customer text and PII inside the record | Reconstruction value against privacy exposure | Stop capture, redact, re-drill |
| Attribute drift | Vendor fields silently renamed between versions | Cheap reuse against schema stability | Freeze a buyer-side schema that does not mirror vendor names |
| Receipt mistaken for undo | "We can reverse it" appears in the runbook | Recovery work displaced onto an unowned step | Any write path with no stated reversal belongs to another decision |
| Volume too high or too low | Either everything is logged or only errors | Storage cost against investigative value | A sample that cannot answer the drill |
| Trails merged | Security events and process evidence in one index | One place to look against conflicting audiences | Questionnaire answers that blend the two |
| Sampling only successes | No record of blocked or missing actions | Review effort against detection coverage | Sample includes blocked and absent records or it proves nothing |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [AI Agent Audit Trail: Prove What the Agent Did and Who Approved It](https://botslave.com/blog/ai-agent-audit-trail).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
