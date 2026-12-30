---
title: "Blocked Crawl Triage: Classify the Response Before You Buy a Fix"
description: "A buyer-side triage for blocked crawls: tell authentication, permission, rate limits, bot challenges and soft blocks apart before paying for a workaround."
canonical_url: "https://botslave.com/blog/blocked-crawl-triage-response-classification"
---

# Blocked Crawl Triage: Classify the Response Before You Buy a Fix

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-10T06:46:49.766Z  
> **Full Technical Research:** [Blocked Crawl Triage: Classify the Response Before You Buy a Fix](https://botslave.com/blog/blocked-crawl-triage-response-classification)

## Summary

A buyer-side triage for blocked crawls: tell authentication, permission, rate limits, bot challenges and soft blocks apart before paying for a workaround.

## Operational Checklist & Key Takeaways

- `AUTH_MISSING_OR_INVALID` — 401 with a `WWW-Authenticate` challenge present.
- `AUTH_INSUFFICIENT` — 403 where credentials were supplied.
- `RATE_LIMIT_SIGNAL` — 429, with `Retry-After` recorded if present.
- `CHALLENGE_PRESENT` — `cf-mitigated: challenge` observed.
- `AMBIGUOUS_SOFT_BLOCK` — timeout, reset, empty or unexpected HTML; hypothesis only.
- `UNKNOWN` — evidence insufficient to classify.

## Architecture & Playbook Outline

- The buyer decision comes before the diagnosis
- What each response class actually establishes
- Keep observation, hypothesis and interpretation separate
- A triage record a buyer can actually use
- Worked example: four responses, one commercial decision
- Failure handling and tradeoffs
- Buyer checklist: questions to ask before paying
- Decide with a record, not a workaround
- References

## Reference Snippets & Decision Tables

| Layer | Question | Example |
| --- | --- | --- |
| Observation | What was received, where and when? | "Route `/catalog/tools` returned 403 at 09:12 UTC; credentials were supplied; no `WWW-Authenticate` header was present." |
| Interpretation | What does the response class establish under its source? | "The server understood the request and refused it; with credentials provided, the protocol says the client should not automatically repeat with the same credentials." |
| Hypothesis | What candidate cause should be tested? | "A role change on the source account may have removed access to this route." |
| Not established | What must not be presented as fact? | "That the source uses bot detection on this route, or that the refusal was caused by automation." |

| Field | Required content | Why it matters |
| --- | --- | --- |
| `record_id` | Stable identifier for the observation | Prevents one response being quoted in three meetings with three meanings. |
| `observed_at` | UTC timestamp, with source timezone if known | Makes the sequence testable against source-side changes. |
| `environment` | Collector, network, account, credential state, permitted-scope reference | Separates a credential problem from a routing or policy problem. |
| `request` | Route, method, requested resource type | A 403 on one route is not a 403 on the whole source. |
| `response` | Status, content-type, `WWW-Authenticate` presence, `Retry-After` value, `cf-mitigated` value, other relevant headers | Captures the protocol evidence without interpreting it. |
| `prior_change` | Deployment, credential rotation, scope change or schedule change | Turns a guess about "something changed" into a dated question. |
| `classification` | One primary class plus any secondary flags | Keeps a combined response from being flattened into one cause. |
| `established` | What the response class proves under its cited source | Stops a status code from being over-read. |
| `not_established` | Candidate causes that remain unproven | Gives the buyer language for a scope conversation. |
| `permitted_next_action` | Stop, ask, wait, narrow scope, or collect more evidence | Connects the diagnosis to an action the buyer may actually take. |
| `owner_decision` | Pay, rescope, hold or stop, with reviewer and review date | Makes the commercial decision explicit and reversible. |
| `redaction_note` | What was removed before sharing | Keeps credential material out of the record. |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Blocked Crawl Triage: Classify the Response Before You Buy a Fix](https://botslave.com/blog/blocked-crawl-triage-response-classification).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
