---
title: "Rule, Parser or LLM: Choosing the Route for a Repeated Data Task"
description: "Decide whether a rule, a parser or an AI model should produce the field before you commission an agent: a comparison protocol and decision table."
canonical_url: "https://botslave.com/blog/rule-parser-or-llm-data-task-route"
---

# Rule, Parser or LLM: Choosing the Route for a Repeated Data Task

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-12-11T06:22:32.337Z  
> **Full Technical Research:** [Rule, Parser or LLM: Choosing the Route for a Repeated Data Task](https://botslave.com/blog/rule-parser-or-llm-data-task-route)

## Summary

Decide whether a rule, a parser or an AI model should produce the field before you commission an agent: a comparison protocol and decision table.

## Operational Checklist & Key Takeaways

- A **rule** applies explicit conditions — a prefix, a range, a required field, a cross-field check. It assumes the deciding information is structured, or can be isolated by a condition somebody can write.
- A **parser** applies a fixed extraction pattern to a known structure — a column, delimiter, selector, table cell or labelled block. It assumes the structure is stable enough that the same pattern finds the field next month.
- An **LLM route** asks a model to produce the field from the record and a prompt, optionally constrained by a schema. It assumes the field needs reading rather than locating, and that review is acceptable for the cases the model gets wrong.
- [Botslave, AI Agents & Intelligent Workflows](https://botslave.com/services/ai-agents) — fetched 2026-12-11. Defines the task and compares a rules-based approach with an AI-assisted one.
- [OpenAI, structured outputs](https://platform.openai.com/docs/guides/structured-outputs) — fetched 2026-12-11. Covers refusals, incomplete responses, API errors and business-rule validation outside the schema.
- [JSON Schema, string](https://json-schema.org/understanding-json-schema/reference/string) — fetched 2026-12-11. Covers pattern matching anywhere within a string.

## Architecture & Playbook Outline

- A route is a claim about where the structure lives
- Fix the field contract before comparing anything
- The decision table
- Original asset: the route comparison worksheet
- Worked example: three fields, three routes
- Failure handling and the tradeoffs
- Acceptance checks before a route is adopted
- Build decision and feasibility CTA
- What this page does not claim
- Sources
- Related research

## Reference Snippets & Decision Tables

| Route | Assumes | Failure to test | Evidence before use | Residue |
| --- | --- | --- | --- | --- |
| Rule | Information is structured, or a condition can isolate it | A near-miss passes; an unanchored pattern accepts a substring | Rule text, allowed values, scored sample with near-misses | Named reviewer or defined fallback |
| Parser | One extraction pattern fits a stable structure | Template change, shifted column, missing label, footnote | Variants covered, selector, sample from every variant | Unparsed records counted, not dropped |
| LLM | The field needs reading and review is acceptable | Schema-valid but business-invalid; refusal; API error | Prompt, schema, business-rule validation, edge-case sample | Same exception path as rule rejects |
| Hybrid | One route locates, another checks or interprets | Routes disagree and nobody owns the tie | Handoff contract and validation layer | A held value with an owner, not an average |

| Column | What it records |
| --- | --- |
| field, contract version | the field and the frozen definition |
| source variants | templates, suppliers, languages or layouts covered |
| route under test | rule, parser, LLM or hybrid, with exact rule, pattern or prompt reference |
| sample and basis | field-instances, and how they were selected |
| ground truth | who labelled, against what, and how disputes were resolved |
| acceptance rule | threshold and exact match rule, fixed before scoring |
| exact and normalised | two counts, kept separate |
| wrong but accepted | passed the route, fails the business check |
| held for review | could not be decided, with the reason |
| reviewer minutes | attention consumed, measured not estimated |
| decision and fallback | adopt, reject, narrow, second route; who owns held values |
| re-run trigger | source, model, prompt or rule change forcing a fresh comparison |

| Failure | How it shows up | Response | Tradeoff |
| --- | --- | --- | --- |
| Unanchored pattern | a substring passes, wrong value accepted | anchor it and add near-misses to the sample | stricter patterns reject valid variants, growing the held queue |
| Schema treated as the business rule | shape-valid value is not on the approved list | validate outside the schema and count rejects | more values held, and somebody must clear them |
| Refusal or incomplete response treated as a value | blank or partial field moves downstream | route it to the exception path | the exception path becomes part of the design |
| Parser drops unparsed records silently | clean success count, incomplete queue | count unparsed as a first-class outcome | the reported success rate falls, honestly |
| Sample covers one template | pilot passes, production fails elsewhere | stratify by source variant and label the gap | labelling effort rises with every variant |
| Ground truth disputed | score depends on who labelled | adjudicate a sample and record the rule | reviewer time before scoring starts |
| Acceptance rule written after results | threshold fits the preferred route | freeze the rule and its date before scoring | a route that would have passed is rejected |
| Residue has no owner | held values age in a queue nobody owns | name the role and review trigger | somebody carries a recurring load |
| Source or model changes | last month's comparison is stale | re-run on a fresh sample | maintenance is recurring work |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Rule, Parser or LLM: Choosing the Route for a Repeated Data Task](https://botslave.com/blog/rule-parser-or-llm-data-task-route).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
