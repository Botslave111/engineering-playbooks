---
title: "Crawler SSRF: URL Admission and Egress Checks Before You Buy"
description: "A buyer's checklist for crawler SSRF: URL allowlists, DNS/IP checks on every redirect, blocked metadata egress, and vendor evidence to request."
canonical_url: "https://botslave.com/blog/crawler-ssrf-url-admission-egress-isolation"
---

# Crawler SSRF: URL Admission and Egress Checks Before You Buy

> **Category:** Automation · **Area:** `web-scraping` · **Published:** 2026-11-14T01:51:43.209Z  
> **Full Technical Research:** [Crawler SSRF: URL Admission and Egress Checks Before You Buy](https://botslave.com/blog/crawler-ssrf-url-admission-egress-isolation)

## Summary

A buyer's checklist for crawler SSRF: URL allowlists, DNS/IP checks on every redirect, blocked metadata egress, and vendor evidence to request.

## Operational Checklist & Key Takeaways

- **Target URL patterns.** Seeds, discovered links and redirect targets are different input paths. Bring representative examples, including a redirected URL if one exists.
- **Deployment environment.** The boundary depends on where the fetch runs and what network it can reach. Describe where the crawler executes and whether it shares a network with other workloads.
- **Observed symptoms.** A concrete event narrows the scope. Bring log lines, scanner findings, unexpected internal hostnames, or an explicit "nothing observed yet."
- **Permitted scope.** Admission needs a definition of allowed destinations. List the hosts, domains and schemes the collection is supposed to use.
- **Existing evidence.** Re-asking for evidence already held wastes the review. Bring any admission policy, redirect handling description, egress rules, rejection logs or prior test results.
- **Host admission on the redirect.** The redirect target is not on the allowlist, so the hop is rejected before a connection is made. This control only exists if the allowlist is applied to redirect targets, not just to the seed.

## Architecture & Playbook Outline

- Why a crawl buyer inherits a network boundary
- Three dated reports that turn this into a procurement question
- Inputs to collect before you evaluate a crawler
- The URL admission and egress acceptance matrix
- Where each check sits in the request path
- Worked example: a permitted URL that redirects to a metadata address
- Failure and edge conditions
- Evidence to request from a supplier
- What this article does not establish
- Scope a URL-admission check on your environment
- Sources

## Reference Snippets & Decision Tables

| Layer | Acceptance question | Evidence to request |
|---|---|---|
| Scheme and host admission | Does the fetcher accept only the schemes it needs, and an explicit host or domain allowlist? Is the request rebuilt from approved parts rather than accepting a complete user-supplied URL? | The admission policy, the allowlist mechanism, and one accepted and one rejected example |
| DNS and IP classification | Does it resolve every address and reject loopback, private (RFC 1918), link-local and cloud-metadata destinations? | A description of the classification, plus a rejection log that shows the resolved address |
| Redirect and re-resolution | Is every hop re-validated? Is the connection pinned to the validated address, or are automatic redirects disabled? | A hop log, the pinning mechanism, and the policy applied to a redirect outside the allowlist |
| Egress boundary | Is the block enforced somewhere other than an application string check, such as a network rule? | The network policy or its description, and a test result |
| Credential and tenant isolation | Are crawl credentials and egress identities separate from other workloads and tenants? | The access model, the account or identity boundary, and who can change it |
| Rejection logging and test result | Does a rejected destination produce a record, and can the supplier run a test on a permitted sample? | A redacted log sample and the test result |

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Crawler SSRF: URL Admission and Egress Checks Before You Buy](https://botslave.com/blog/crawler-ssrf-url-admission-egress-isolation).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
