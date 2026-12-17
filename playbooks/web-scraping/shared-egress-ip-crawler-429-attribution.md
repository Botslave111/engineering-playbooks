---
title: "Shared Egress IPs: Why Your Crawler Gets 429s and How to Prove It"
description: "Diagnose 429s and soft blocks from shared NAT or proxy egress: per-IP limits, session affinity, forwarded-header trust and a request-level attribution ledger."
canonical_url: "https://botslave.com/blog/shared-egress-ip-crawler-429-attribution"
---

# Shared Egress IPs: Why Your Crawler Gets 429s and How to Prove It

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-13T07:26:02.260Z  
> **Full Technical Research:** [Shared Egress IPs: Why Your Crawler Gets 429s and How to Prove It](https://botslave.com/blog/shared-egress-ip-crawler-429-attribution)

## Summary

Diagnose 429s and soft blocks from shared NAT or proxy egress: per-IP limits, session affinity, forwarded-header trust and a request-level attribution ledger.

## Operational Checklist & Key Takeaways

- **Missing egress identity.** If the supplier cannot state how `egress_ip` was observed, the ledger is an opinion. Require the method in writing, or mark the field `unknown`.
- **Retry accounting.** If retries do not increment `attempt_number`, the 429 rate is understated and the first failure appears late. Reconcile original attempts and retries.
- **Clock drift.** Workers in different regions can write out-of-order timestamps. Use UTC, document the clock source and avoid comparing unsynchronized windows.
- **Connection pressure versus rate limiting.** The AWS connection limit is not a 429 threshold. Treat connection errors as a separate class.
- **Header trust.** `X-Forwarded-For` and `Forwarded` can be absent, incomplete or modified. They are diagnostic only when the trust boundary is known.
- **Permission and coverage.** The article assumes a permission basis and does not decide legality or terms compliance. A source may not return 429, may enforce a limit silently or may change behaviour. Record those unknowns rather than guessing.

## Architecture & Playbook Outline

- A 429 names a limit, not the identity behind it
- Shared egress collapses several identities onto one address
- Four identities to separate
- Inputs, outputs and the evidence contract
- A controlled test matrix
- Worked example: the Egress Attribution Ledger
- Failure modes and tradeoffs
- Acceptance checks for a pilot
- What to send for a feasibility discussion
- Sources

## Reference Snippets & Decision Tables

| Candidate identity | Pattern to look for | First controlled test |
|---|---|---|
| Egress IP or address range | 429s cluster on one public address across sessions and accounts | Hold session, account, target and rate constant; vary only the egress identity |
| Session or cookie | 429s follow one session across egress identities | Hold IP, account and target constant; vary only the session |
| Account or credential | 429s follow one masked account across sessions and addresses | Hold IP, session and target constant; vary only the account, where permitted |
| Challenge or soft block | A response that is not a 429 and does not contain the expected record | Record the response class and marker before forcing it into the 429 category |

| Test | Question | What it can support | Limitation |
|---|---|---|---|
| Same URL and rate, two egress identities, same session and account | Does the outcome follow the IP? | An IP- or address-range-scoped hypothesis | The IPs may share an ASN, subnet or upstream proxy |
| Same egress IP, two sessions, same account and target | Does the outcome follow the session? | A session- or cookie-scoped hypothesis | The new session may lose required state |
| Same session, two accounts, same IP and target | Does the outcome follow the account? | An account- or credential-scoped hypothesis | The accounts may differ in permissions or history |
| Same failing window, repeated another day | Is the pattern stable or temporal? | A recurring limit versus a one-off event | Traffic mix may change |
| Honour `Retry-After`, then retry once | Does the stated wait restore access? | Whether the source's guidance is sufficient here | Success does not identify the counter |

| Egress IP | Attempts | 429s | 429 rate | Sessions seen | First 429 | `Retry-After` |
|---|---:|---:|---:|---:|---:|---|
| A | 600 | 96 | 16.0% | 18 | minute 4 | 30s on 18 responses |
| B | 360 | 12 | 3.3% | 14 | minute 16 | none |
| C | 240 | 4 | 1.7% | 8 | minute 19 | none |
| Total | 1,200 | 112 | 9.3% | 40 | — | — |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Shared Egress IPs: Why Your Crawler Gets 429s and How to Prove It](https://botslave.com/blog/shared-egress-ip-crawler-429-attribution).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
