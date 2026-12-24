---
title: "Shopee Security Headers: TLS, Tokens & Bot Detection"
description: "An evidence-led breakdown of Shopee security headers, anti-bot security framework, session tokens, TLS fingerprints (JA3/JA4), and bot detection—with test matrices and diagnostic tools."
canonical_url: "https://botslave.com/blog/shopee-security-headers-tls-tokens-bot-detection"
---

# Shopee Security Headers: TLS, Tokens & Bot Detection

> **Category:** Security research · **Area:** `web-scraping` · **Published:** 2026-10-21T07:37:23.785Z  
> **Full Technical Research:** [Shopee Security Headers: TLS, Tokens & Bot Detection](https://botslave.com/blog/shopee-security-headers-tls-tokens-bot-detection)

## Summary

An evidence-led breakdown of Shopee security headers, anti-bot security framework, session tokens, TLS fingerprints (JA3/JA4), and bot detection—with test matrices and diagnostic tools.

## Operational Checklist & Key Takeaways

- **Encoding:** representing data in another form for transmission or storage.
- **Encryption:** protecting confidentiality through a cryptographic mechanism and keys.
- **MACs and signatures:** supporting authenticity or integrity checks, depending on the mechanism.
- **Tokens:** a role-based label; a token may be an opaque reference, structured data or cryptographically protected data.
- [MDN — Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Authorization): authentication schemes in HTTP.
- [MDN — Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cookie): cookies in requests.

## Architecture & Playbook Outline

- 1. What are Shopee security headers?
- 2. Classifying headers: session state, context and custom fields
- 3. Tokens, signatures, encryption and Base64 are different concepts
- 4. TLS, certificate authorities and certificate pinning
- 5. What do JA3 and JA4 TLS fingerprints tell us?
- 6. Bot detection: rules, behavior and risk scoring
- 7. Device fingerprints and Play Integrity are not interchangeable
- 8. Shopee SG case study: what was actually observed?
- 9. A test matrix for isolating causes
- 10. Common mistakes in security-header analysis
- 11. Frequently asked questions
- 12. Conclusions and references

## Reference Snippets & Decision Tables

| Group | Examples to identify | A useful research question |
| --- | --- | --- |
| Content information | `Content-Type`, `Accept` | What does the client send, and which response format does it expect? |
| Authentication | `Authorization`, where the protocol uses it | Which authentication scheme is involved? |
| Session state | `Cookie` and application-specific session fields | When was the session created, and which actions changed it? |
| Browser context | `Origin`, `Referer`, `Sec-Fetch-*` | In which context did the request originate? |
| Application-specific fields | `af-ac-enc-dat`, `af-ac-enc-sz-token`, `x-sap-access-*` | Where do these occur, and how do they relate to sessions and actions? |
| Response evidence | HTTP status, response headers and error codes in the body | Is the failure at the transport, HTTP or application layer? |

| Field or group | What a sample can establish | What requires additional evidence |
| --- | --- | --- |
| `af-ac-enc-dat` | Presence, size, character representation and changes between samples | Specific hardware fields inside it, encryption layers or key location |
| `af-ac-enc-sz-token` | Presence or absence, and when it appears relative to session establishment | Which component issues it, and its expiration or revocation rules |
| `x-sap-access-*` | Which members occur in a sample and whether they change together | The exact signing algorithm and which request components are bound to it |

```text
Sample A: request_id changes; field X changes; session_label stays the same
Sample B: request_id changes; field X changes; session_label stays the same
Sample C: a new session is created; X changes; session_label changes
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [Shopee Security Headers: TLS, Tokens & Bot Detection](https://botslave.com/blog/shopee-security-headers-tls-tokens-bot-detection).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
