---
title: "AI Agent Model Deprecation: Regression-Test Data Extraction"
description: "A buyer's regression pack for AI agent model retirements: inventory pinned model IDs, freeze a field-level golden set, shadow-run the replacement, and gate cutover on evidence."
canonical_url: "https://botslave.com/blog/ai-agent-model-deprecation-regression-pack"
---

# AI Agent Model Deprecation: Regression-Test Data Extraction

> **Category:** Automation · **Area:** `ai-agents` · **Published:** 2026-11-23T07:10:08.463Z  
> **Full Technical Research:** [AI Agent Model Deprecation: Regression-Test Data Extraction](https://botslave.com/blog/ai-agent-model-deprecation-regression-pack)

## Summary

A buyer's regression pack for AI agent model retirements: inventory pinned model IDs, freeze a field-level golden set, shadow-run the replacement, and gate cutover on evidence.

## Operational Checklist & Key Takeaways

- Anthropic, "Model deprecations": https://platform.claude.com/docs/en/about-claude/model-deprecations
- Anthropic, "Model deprecations — notifications": https://platform.claude.com/docs/en/about-claude/model-deprecations#notifications
- Google, "Gemini API deprecations": https://ai.google.dev/gemini-api/docs/deprecations
- Google, "Gemini 2.5 Pro models" entry: https://ai.google.dev/gemini-api/docs/deprecations#gemini-2.5-pro-models
- Hacker News search results (Algolia API), query "model deprecation": https://hn.algolia.com/api/v1/search?query=model%20deprecation&tags=story&hitsPerPage=10
- Botslave, "AI Agent for Product Data Quality: Propose, Approve, Apply": https://botslave.com/blog/ai-agent-product-data-quality-fix-loop

## Architecture & Playbook Outline

- A retirement notice is a forced change with a deadline
- Build the inventory before the notice becomes urgent
- Freeze a task-specific golden set
- A compact data contract for the frozen set
- Shadow-run the replacement and classify every difference
- Gate cutover, and plan for a rollback that may not exist
- Failure modes to design out
- Outputs a buyer should ask for
- Feasibility: what to send before a scoped review
- Sources
- Related research

## Reference Snippets & Decision Tables

| Field | Example | Why it is needed |
|---|---|---|
| `path_id` | `extract-invoice-apac` | Names the workflow that would break |
| `environment` | `production` | Separates live traffic from experiments |
| `model_or_agent_id` | `provider-model-id` | The identifier the provider retires or reroutes |
| `alias_or_route` | `stable-alias` | Shows whether traffic is pinned or auto-routed |
| `pinned` | `yes / no` | Forces a decision about silent routing |
| `task_type` | `invoice_extraction` | Groups paths by the work being tested |
| `prompt_version` | `prompt-2026-09-14` | A model swap is also a prompt-behaviour test |
| `tool_schema_version` | `tools-2026-10-02` | Tool behaviour is part of the tested surface |
| `validator_version` | `rules-2026-11-01` | Separates model drift from rule drift |
| `owner` | `data-ops-lead` | Names the person who approves a change |
| `provider_notice_url` | `https://...` | Keeps the dated source beside the date |
| `notice_fetched_at` | `2026-11-23` | A schedule can change; the snapshot cannot |
| `replacement_candidate` | `candidate-b` | Forces the replacement to be named |
| `traffic_share` | `40%` | Prioritises the first shadow run |

| Field | Type | Rule |
|---|---|---|
| `case_id` | string | Unique across the set; duplicate IDs are rejected |
| `task_type` | enum | One of the buyer's defined task classes |
| `input_ref` | string | Redacted pointer to the stored input; no credentials |
| `input_captured_at` | ISO 8601 UTC | Required; records when the input was observed |
| `field_name` | string | One row per expected output field |
| `expected_value` | string or null | Null allowed only when `null_allowed` is true |
| `null_allowed` | boolean | Must be justified in `notes` when true |
| `match_rule` | enum | Exact, casefold, date-normalised, currency-code or decimal tolerance |
| `label_status` | enum | `proposed`, `approved` or `disputed` |
| `label_owner` | string | Required for every approved label |
| `labeled_at` | ISO 8601 UTC | Required for every approved label |
| `set_version` | string | Increments on any change; frozen sets are never edited in place |
| `notes` | string | Short reason for a null, a dispute or an unusual match |

```text
provider notice + config export
        |
        v
[1] inventory every model / agent ID and owner
        |
        v
[2] freeze redacted inputs + expected fields + match rules (hash)
        |
        v
[3] replay current workflow -> baseline outputs
        |
        v
[4] shadow-run replacement -> candidate outputs
        |
        v
[5] compare per field -> pass / soft drift / hard regression / no output
        |
        v
[6] reviewer packet -> cutover, hold, or rollback plan
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [AI Agent Model Deprecation: Regression-Test Data Extraction](https://botslave.com/blog/ai-agent-model-deprecation-regression-pack).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
