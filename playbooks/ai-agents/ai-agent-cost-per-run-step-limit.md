---
title: "AI Agent Cost per Run: A Step Limit Is Not a Spend Limit"
description: "A turn cap ends the loop; it does not cap tokens, tool calls or a repeated write. Meter one agent run in money and side effects, with signable stop conditions."
canonical_url: "https://botslave.com/blog/ai-agent-cost-per-run-step-limit"
---

# AI Agent Cost per Run: A Step Limit Is Not a Spend Limit

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-12-04T11:24:13.296Z  
> **Full Technical Research:** [AI Agent Cost per Run: A Step Limit Is Not a Spend Limit](https://botslave.com/blog/ai-agent-cost-per-run-step-limit)

## Summary

A turn cap ends the loop; it does not cap tokens, tool calls or a repeated write. Meter one agent run in money and side effects, with signable stop conditions.

## Operational Checklist & Key Takeaways

- A **run** is one execution from trigger to terminal state.
- A **step** is one loop iteration, which is what a step cap or a turn cap counts in the two documents above.
- A **tool call** is one invocation of an external operation by the agent, split into reads and writes because only the writes can outlive the run.
- A **usage unit** is one unit of model consumption as your provider meters it. This page prices nothing, so it never turns that unit into money; a dated line on your invoice does.
- A **side effect** is a write that survives the run: a record created, a message sent, money moved.
- A **reviewer-minute** is one minute of one person's attention at a gate, and it is the unit that decides whether the human step is affordable.

## Architecture & Playbook Outline

- A step limit answers a loop question
- Four units, and only one of them is capped
- Why a stopped loop can already have written twice
- What a run ledger has to record
- Original asset: the run ledger and the stop-condition sheet
- Worked example: capped at 25 steps, still over budget
- Failure handling and the tradeoffs behind it
- Acceptance checks before you sign a usage limit
- Where this sits next to the rest of the work
- What makes this a feasibility conversation
- Sources
- Related research

## Reference Snippets & Decision Tables

| Column | Records |
| --- | --- |
| run_id, trigger, task | identity, what started it, what it was asked to do |
| tools_allowed | the tools the run may call, each marked read or write |
| loop_bound_type, loop_bound_value | whether the configured bound counts steps or turns, and its value |
| steps_used, tool_calls_read, tool_calls_write | what the run actually consumed |
| usage_units, rate_source, rate_date | metered model units, and the dated invoice line the rate came from |
| spend | usage_units × rate, plus any fixed line you choose to attribute |
| wall_clock_seconds | elapsed time, measured on a stated clock |
| write_attempts, writes_intended | every attempt, including repeats, against the writes that were meant |
| read_back_confirmed, duplicates_found, refused | what the destination shows afterwards |
| stop_reason, terminal_state | which ceiling tripped, and how the run ended |
| owner_role, closed_at | who answers for the row, and when it stopped moving |

| Ceiling | Unit counted | Trip action | Raise authority | Evidence on trip | What it cannot do |
| --- | --- | --- | --- | --- | --- |
| Step or turn bound | loop iterations | stop the loop, write the ledger row | named role, with a dated raise record | terminal state plus step count | bound spend, or undo a write |
| Spend ceiling | metered units × dated rate | stop, hand the partial ledger to a reviewer | named role plus finance sign-off | units, rate source, running spend | report spend when no rate is recorded |
| Tool-call ceiling | external invocations, split read and write | stop before the next call | named role | call count by tool | catch a repeat made inside a single step |
| Write-attempt ceiling | attempts per operation | stop that operation, keep reads | named role | attempts, keys, read-backs | prove the destination honoured a key |
| Wall-clock ceiling | seconds on a named clock | stop, mark the run as partial | named role | start, stop, timezone | measure work already committed |
| Duplicate guard | repeated key per operation | refuse the repeat until a read-back returns | system owner | key, read-back result | prevent a duplicate created before the key |
| Human gate | reviewer-minutes | hold the write for the approver role | the approver's own role | approval record, reviewer minutes | make the gate affordable |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| Only a step bound is configured | the loop stops and the spend is unknown | add a spend line with a dated rate source | somebody must keep the rate current |
| The bound is raised to unblock one run | the limit becomes a formality | require a dated raise record with an expiry | an expired raise has to be noticed, which is another check |
| A repeat is sent without the same key | two records for one intent | read the record back per write, and refuse the repeat until it is read | every read-back costs a call and a minute |
| No read-back exists | a success message becomes the evidence | add the read-back query to the ledger before widening | the first read-back often fails for reasons unrelated to the agent |
| The metering unit changes | the spend series breaks at an invisible seam | record unit, rate source and date on every run | a longer ledger row |
| The rate is missing | spend is silently zero in a total | label it unknown and keep it out of comparisons | unknown values block a summary, on purpose |
| The bound is set too tight | runs stop before useful work and the team raises it | measure the distribution of steps before choosing a bound | a higher bound raises exposure while you measure |
| Reviewer minutes are unmeasured | the gate looks free and is not | time a sample of approvals | timing reviewers is intrusive and has to be agreed |
| Abandoned runs are counted from the agent's log | the shortfall is arithmetically invisible | take the started count from the trigger source | an independent count can disagree, and the disagreement is the finding |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [AI Agent Cost per Run: A Step Limit Is Not a Spend Limit](https://botslave.com/blog/ai-agent-cost-per-run-step-limit).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
