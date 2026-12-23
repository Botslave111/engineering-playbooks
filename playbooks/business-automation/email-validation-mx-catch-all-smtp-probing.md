---
title: "How to Validate Email Addresses Without Sending Mail: MX Records, Catch-Alls, SMTP Probing"
description: "Syntax checks and MX lookups are the easy part of email validation. The hard part is knowing what each signal proves — null MX, catch-all domains, and the limits of SMTP probing."
canonical_url: "https://botslave.com/blog/email-validation-mx-catch-all-smtp-probing"
---

# How to Validate Email Addresses Without Sending Mail: MX Records, Catch-Alls, SMTP Probing

> **Category:** Lead operations · **Area:** `business-automation` · **Published:** 2026-10-21  
> **Full Technical Research:** [How to Validate Email Addresses Without Sending Mail: MX Records, Catch-Alls, SMTP Probing](https://botslave.com/blog/email-validation-mx-catch-all-smtp-probing)

## Summary

Syntax checks and MX lookups are the easy part of email validation. The hard part is knowing what each signal proves — null MX, catch-all domains, and the limits of SMTP probing.

## Operational Checklist & Key Takeaways

- **Anti-enumeration defenses.** Large providers deliberately stopped answering honestly years ago, precisely because probing was used to harvest valid addresses. A 250 from them is close to meaningless; a 550 may be policy, not absence.
- **Greylisting and tempfails.** A `450`/`451` can mean "come back later" (greylisting), rate limiting of *your* probing IP, or a tarpit deliberately slowing you down. It is not a verdict in either direction.
- **Your reputation, not theirs.** Probing is done from your IP. Datacenter IPs are frequently refused outright, and sustained probing patterns get IPs listed. The probe measures your standing with their filters as much as the mailbox.
- **Never merge them into "valid".** Keep a separate bucket with its own sending policy (for outreach: send later, send fewer, watch the first bounces closely).
- **Never auto-delete them either.** A catch-all domain contains real people; the CEO's address is in there next to a thousand invented strings. Deleting the bucket deletes your best leads along with the noise.
- **Cache the verdict per domain**, not per address, and re-check periodically — catch-all status is a server configuration, and configurations change.

## Architecture & Playbook Outline

- 1. Four questions, not one
- 2. Layer one: syntax, and why it is not trivial
- 3. Layer two: MX records — the domain's front door
- 4. Layer three: SMTP probing — useful, and a compulsive liar
- 5. Catch-all domains: where mailbox validation ends
- 6. Supporting signals that are actually worth collecting
- 7. Designing the pipeline: verdicts with evidence, not scores
- 8. Frequently asked questions
- References

## Reference Snippets & Decision Tables

```js
// Node.js — no dependencies, built-in dns module
const dns = require('node:dns/promises');

async function mxFor(domain) {
  try {
    const records = await dns.resolveMx(domain);
    return records.sort((a, b) => a.priority - b.priority);
  } catch (e) {
    if (e.code === 'ENODATA' || e.code === 'ENOTFOUND') return [];
    throw e;
  }
}
```

```python
# Python — with dnspython (pip install dnspython)
import dns.resolver

def mx_for(domain: str):
    try:
        answers = dns.resolver.resolve(domain, "MX")
        return sorted((r.preference, str(r.exchange)) for r in answers)
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
        return []
```

```
S: 220 mx.example.net ESMTP ready
C: EHLO validator.example.com
S: 250 Hello
C: MAIL FROM:<check@example.com>
S: 250 OK
C: RCPT TO:<person@example.com>
S: 250 OK            <- mailbox accepted?
C: RSET / QUIT
```

## Full Analysis

Read the complete write-up with benchmarks, failure modes, and references: [How to Validate Email Addresses Without Sending Mail: MX Records, Catch-Alls, SMTP Probing](https://botslave.com/blog/email-validation-mx-catch-all-smtp-probing).

---
*Maintained by [Botslave Engineering](https://botslave.com).*
